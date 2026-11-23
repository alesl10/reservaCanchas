# api-turnos :3003

Microservicio de **reservas** y **disponibilidad horaria**. Concentra la lógica de negocio que
antes vivía en triggers de BD.

- Base de datos: tabla `reservas` + lectura de `configuraciones`.
- Dependencias salientes: `api-usuarios` (validar cliente, descuento), `api-canchas` (precio,
  nombres de canchas para los insights) y `api-notificaciones` (avisos por mail, *fire-and-forget*).
- Servicio externo (opcional): **Google Gemini**, para el resumen en texto de `GET /reservas/insights`.
- Consumido internamente por: `api-usuarios` (estadísticas + validar reservas al borrar cliente),
  `api-canchas` (reservas activas al inactivar/borrar cancha, y `GET /disponibilidad` desde el
  chatbot) y `api-pagos` (verificar/confirmar).
- Variables de entorno: `PORT`, `DATABASE_URL`, `USUARIOS_URL`, `CANCHAS_URL`, `NOTIFICACIONES_URL`
  (vacía = sin mails), `SENA_PORCENTAJE_DEFAULT`, `HORAS_ANTICIPACION_MIN`, `DURACION_MAXIMA_HORAS`,
  `INTERNAL_SECRET`, `GEMINI_API_KEY`, `GEMINI_MODEL`.
- Seguridad: `InternalAuthGuard` global → **403** si la request no trae `x-internal-secret` (no pasó
  por el gateway). Exentos: `OPTIONS` y `GET /health` (health check → `{ status: 'ok' }`).

## Entidad

```mermaid
classDiagram
    class Reserva {
        +int id
        +int canchaId
        +int clienteId
        +date fecha
        +time horaInicio
        +time horaFin
        +decimal precioTotal
        +decimal descuentoAplicado
        +decimal senaRequerida
        +string estado
        +text observaciones
        +Date fechaCreacion
        +Date fechaCancelacion
        +text razonCancelacion
    }
```

- `Reserva.estado`: `pendiente` · `confirmada` · `cancelada` · `completada` · `no_show`

> No almacena `sena_pagada` ni `pago_completo`: el estado de pago se deriva de api-pagos.

## Máquina de estados de una reserva

```mermaid
stateDiagram-v2
    [*] --> pendiente : POST /reservas
    pendiente --> confirmada : pago cubre seña o PATCH estado=confirmada
    pendiente --> cancelada : PATCH estado=cancelada
    confirmada --> completada : PATCH estado=completada
    confirmada --> cancelada : PATCH estado=cancelada
    confirmada --> no_show : PATCH estado=no_show
    cancelada --> [*]
    completada --> [*]
    no_show --> [*]
```

## Endpoints

| Método | URL | Éxito | Descripción |
|--------|-----|-------|-------------|
| GET | `/reservas` | 200 | Listar reservas (filtros validados) |
| GET | `/reservas/:id` | 200 | Obtener una reserva |
| POST | `/reservas` | 201 | Crear reserva |
| PATCH | `/reservas/:id` | 200 | Cambiar estado |
| DELETE | `/reservas/:id` | 204 | Eliminar reserva |
| GET | `/disponibilidad` | 200 | Horarios ocupados de una cancha en una fecha (pública) |
| GET | `/reservas/insights?semanas=` | 200 | Tendencia semanal de reservas + resumen con IA (solo `admin`) |

---

### `GET /reservas`

Filtros (query, validados por `QueryReservasDto`): `fecha`, `desde` (reservas con fecha ≥ ese día;
lo usan api-canchas/api-usuarios para verificar reservas a futuro), `canchaId`, `clienteId`,
`estado` (enum), `limite`.

> **Scope por dueño:** si `x-user-rol` = `cliente`, el controller fuerza `clienteId` con el
> `x-cliente-id` del token (inyectado por el gateway) e **ignora** el `clienteId` de la query, para
> que un cliente solo vea sus reservas. Un `admin` puede filtrar por cualquier `clienteId`.

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant R as ReservasController
    participant S as ReservasService
    participant DB as PostgreSQL

    Cliente->>GW: GET /reservas?clienteId=&estado=&...
    GW->>R: findAll(query, x-user-rol, x-cliente-id)
    Note over R: ValidationPipe valida estado ∈ enum
    Note over R: si rol=cliente → clienteId = x-cliente-id (ignora query)
    R->>S: findAll(filtros)
    S->>DB: SELECT reservas (filtros + orden)
    S-->>Cliente: 200 reservas[]
```

### `GET /reservas/:id`

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant R as ReservasController
    participant S as ReservasService
    participant DB as PostgreSQL

    Cliente->>GW: GET /reservas/:id
    GW->>R: findOne(id, x-user-rol, x-cliente-id)
    R->>S: findOne(id, ownerClienteId)
    S->>DB: SELECT reserva WHERE id
    alt no existe
        S-->>Cliente: 404 Not Found
    else rol=cliente y la reserva no es suya
        S-->>Cliente: 403 Forbidden
    else
        S-->>Cliente: 200 reserva
    end
```

### `POST /reservas`  (creación con validaciones cross-service)

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant R as ReservasController
    participant S as ReservasService
    participant DB as PostgreSQL
    participant U as api-usuarios
    participant C as api-canchas
    participant N as api-notificaciones

    Cliente->>GW: POST /reservas (CreateReservaDto)
    GW->>R: create(dto)
    R->>S: create(dto)

    S->>S: validarHorario() — 1..3h, 08:00–23:00
    S->>DB: validarDisponibilidad() — sin solapamiento
    alt horario inválido / solapado
        S-->>Cliente: 400 / 409
    end

    S->>C: GET /canchas/:id  (validarCancha)
    alt cancha no existe
        C-->>Cliente: 404
    else estado != disponible (mantenimiento / fuera_servicio)
        S-->>Cliente: 400 La cancha no admite reservas
    end

    S->>U: GET /clientes/:id  (validarCliente)
    alt cliente no existe
        U-->>Cliente: 404
    else activo
        S->>DB: COUNT no_show del cliente
        Note over S: auto-bloqueo si ≥ max_no_shows_bloqueo
        alt suspendido/bloqueado o supera no-shows
            S-->>Cliente: 400 Bad Request
        end
    end

    par calcular precio
        S->>C: GET /canchas/:id  (precio por hora)
    and
        S->>U: GET /clientes/:id/descuento
    end
    S->>DB: SELECT sena_porcentaje (configuraciones)
    S->>S: precioTotal = precio×horas×(1-desc)<br/>senaRequerida = precioTotal×seña%
    S->>DB: INSERT reserva (estado=pendiente)
    S-->>Cliente: 201 reserva
    opt NOTIFICACIONES_URL configurada (fire-and-forget, no se espera)
        S-)N: POST /notificaciones/reservas {evento: creada, ...}
    end
```

> El aviso por mail se dispara **después** de responder y sin esperar el resultado: si
> api-notificaciones o el SMTP fallan, la reserva ya quedó creada y el error solo se loguea. Ver
> [`api-notificaciones.md`](./api-notificaciones.md).

### `PATCH /reservas/:id`  (cambio de estado)

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant R as ReservasController
    participant S as ReservasService
    participant DB as PostgreSQL
    participant N as api-notificaciones

    Cliente->>GW: PATCH /reservas/:id {estado, razonCancelacion?}
    GW->>R: updateEstado(id, dto, x-user-rol, x-cliente-id)
    R->>S: updateEstado(id, dto, ownerClienteId)
    S->>DB: SELECT reserva
    alt no existe
        S-->>Cliente: 404 Not Found
    else rol=cliente y la reserva no es suya
        S-->>Cliente: 403 Forbidden
    else existe
        opt estado = cancelada
            S->>S: setear fechaCancelacion + razonCancelacion
        end
        Note over S: no_show / completada NO sincronizan al cliente<br/>(se derivan en GET /clientes/:id/estadisticas)
        S->>DB: UPDATE reserva SET estado
        opt el estado cambió y es confirmada o cancelada
            S-)N: POST /notificaciones/reservas {evento: confirmada | cancelada, ...}
        end
        S-->>Cliente: 200 reserva actualizada
    end
```

### `DELETE /reservas/:id`

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant R as ReservasController
    participant S as ReservasService
    participant DB as PostgreSQL

    Cliente->>GW: DELETE /reservas/:id
    GW->>R: remove(id, x-user-rol, x-cliente-id)
    R->>S: remove(id, ownerClienteId)
    S->>DB: SELECT reserva
    alt no existe
        S-->>Cliente: 404 Not Found
    else rol=cliente y la reserva no es suya
        S-->>Cliente: 403 Forbidden
    else existe
        S->>DB: DELETE reserva
        S-->>Cliente: 204 No Content
    end
```

### `GET /disponibilidad`

Recurso propio (controller `DisponibilidadController`) que reutiliza `ReservasService`. Query
requerido: `canchaId`, `fecha`.

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant D as DisponibilidadController
    participant S as ReservasService
    participant DB as PostgreSQL

    Cliente->>GW: GET /disponibilidad?canchaId=&fecha=
    GW->>D: getDisponibilidad(QueryDisponibilidadDto)
    D->>S: getDisponibilidad(canchaId, fecha)
    S->>DB: SELECT reservas (pendiente/confirmada) WHERE cancha+fecha
    S-->>Cliente: 200 {canchaId, fecha, ocupados[]}
```

---

### `GET /reservas/insights`  (tendencias con IA, solo admin)

Para el dashboard del administrador. Query: `semanas` (entero 2–12, default 6, incluye la semana
actual). Responde **403** si `x-user-rol` ≠ `admin`. Se declara antes de `GET /reservas/:id` para que
`insights` no se interprete como un id.

Respuesta:
`{ porSemana[{semana, cantidad}], porCancha[{canchaId, nombre, actual, anterior}], totalActual,
totalAnterior, variacionPorcentual, resumen | null, generadoConIa }`.

Los números se calculan **siempre con SQL** (reservas no canceladas, semanas de lunes a domingo); a
Gemini solo se le pide que los **redacte** en 2–3 oraciones, con la instrucción de no inventar
datos. Si Gemini no está configurado, falla o tarda más de 12 s, `resumen` queda `null` y
`generadoConIa: false`.

```mermaid
sequenceDiagram
    actor Admin
    participant GW as Gateway
    participant R as ReservasController
    participant S as ReservasService
    participant DB as PostgreSQL
    participant C as api-canchas
    participant G as Gemini

    Admin->>GW: GET /reservas/insights?semanas=6
    GW->>R: getInsights(query, x-user-rol)
    alt rol != admin
        R-->>Admin: 403 Forbidden
    else admin
        R->>S: getInsights(semanas)
        S->>DB: COUNT reservas por semana (date_trunc week, estado != cancelada)
        S->>DB: COUNT por cancha: semana actual vs. anterior
        S->>C: GET /canchas (nombres; si falla usa "Cancha N")
        S->>S: totales + variacionPorcentual
        S->>G: generateContent(prompt con los números)
        alt Gemini responde
            G-->>S: resumen (2–3 oraciones)
            S-->>Admin: 200 {porSemana, porCancha, totales, resumen, generadoConIa: true}
        else sin key / error / timeout
            S-->>Admin: 200 {porSemana, porCancha, totales, resumen: null, generadoConIa: false}
        end
    end
```

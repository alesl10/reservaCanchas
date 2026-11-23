# api-canchas :3002

Microservicio de **gestión de canchas** y del **chatbot con IA** para buscarlas y reservarlas.

- Base de datos: tabla `canchas`.
- Dependencia saliente: `api-turnos` (verificar reservas activas antes de inactivar/eliminar una
  cancha, y consultar `GET /disponibilidad` desde el chatbot).
- Servicios externos (opcionales): **Google Gemini** (function calling del chatbot) y **Nominatim /
  OpenStreetMap** (geocodificar lugares de referencia: caché en memoria, máx. 1 req/s, timeout 5 s).
- Variables de entorno: `PORT`, `DATABASE_URL`, `TURNOS_URL`, `INTERNAL_SECRET`, `GEMINI_API_KEY`,
  `GEMINI_MODEL` (default `gemini-flash-lite-latest`), `GEMINI_TIMEOUT_MS` (default 45000),
  `NOMINATIM_USER_AGENT`.
- Seguridad: `InternalAuthGuard` global → **403** si la request no trae `x-internal-secret` (no pasó
  por el gateway). Exentos: `OPTIONS` y `GET /health` (health check → `{ status: 'ok' }`).

## Entidad

```mermaid
classDiagram
    class Cancha {
        +int id
        +string nombre
        +int capacidad
        +decimal precioPorHora
        +text descripcion
        +string zona
        +string emailContacto
        +decimal latitud
        +decimal longitud
        +string estado
        +Date createdAt
        +Date updatedAt
    }
```

- `nombre` es único; `capacidad` por defecto 22 (10 = fútbol 5, 14 = fútbol 7, 22 = fútbol 11).
- `zona` (barrio), `latitud`/`longitud` los usa el chatbot para filtrar y ordenar por cercanía;
  `emailContacto` lo usa api-notificaciones para avisarle a la cancha de cada reserva.
- `Cancha.estado`: `disponible` · `mantenimiento` · `fuera_servicio`

## Endpoints

| Método | URL | Éxito | Descripción |
|--------|-----|-------|-------------|
| GET | `/canchas` | 200 | Listar canchas |
| GET | `/canchas/:id` | 200 | Obtener una cancha |
| POST | `/canchas` | 201 | Crear cancha |
| PUT | `/canchas/:id` | 200 | Actualizar datos |
| PATCH | `/canchas/:id` | 200 | Actualizar estado (409 al inactivar con reservas activas) |
| DELETE | `/canchas/:id` | 204 | Eliminar cancha (409 si tiene reservas activas) |
| POST | `/canchas/chat` | 201 | Chatbot con IA: busca canchas y propone reservas (no las crea) |

> **Nota REST — público:** `GET /canchas` y `POST /canchas/chat` son accesibles **sin token** (el
> gateway las trata como públicas); el resto exige `Authorization: Bearer`. En el chat el token es
> opcional: si viene, el gateway inyecta `x-user-rol` y `x-cliente-id`, y solo un `cliente` logueado
> recibe propuestas de reserva sin `requiereLogin`.

---

### `GET /canchas`  ·  `GET /canchas/:id`

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant C as CanchasController
    participant S as CanchasService
    participant DB as PostgreSQL

    Cliente->>GW: GET /canchas  (o /canchas/:id)
    GW->>C: findAll() / findOne(id)
    C->>S: findAll | findOne
    S->>DB: SELECT canchas
    alt findOne y no existe
        S-->>Cliente: 404 Not Found
    else
        S-->>Cliente: 200 canchas[] | cancha
    end
```

### `POST /canchas`

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant C as CanchasController
    participant S as CanchasService
    participant DB as PostgreSQL

    Cliente->>GW: POST /canchas (CreateCanchaDto)
    GW->>C: create(dto)
    C->>S: create(dto)
    S->>DB: INSERT canchas
    alt nombre duplicado
        S-->>Cliente: 409 Conflict
    else
        S-->>Cliente: 201 cancha
    end
```

### `PUT /canchas/:id`

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant C as CanchasController
    participant S as CanchasService
    participant DB as PostgreSQL

    Cliente->>GW: PUT /canchas/:id (UpdateCanchaDto)
    GW->>C: update(id, dto)
    C->>S: update(id, dto)
    S->>DB: SELECT cancha
    alt no existe
        S-->>Cliente: 404 Not Found
    else existe
        S->>DB: UPDATE canchas
        S-->>Cliente: 200 cancha actualizada
    end
```

### `PATCH /canchas/:id`  (actualizar estado)

Pasar una cancha a un estado **inactivo** (`mantenimiento` / `fuera_servicio`) no debe abandonar
reservas activas a futuro: se consulta a api-turnos (dueño de las reservas) y se rechaza con **409**
si las hay. El paso a `disponible` no requiere esa verificación.

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant C as CanchasController
    participant S as CanchasService
    participant DB as PostgreSQL
    participant T as api-turnos :3003

    Cliente->>GW: PATCH /canchas/:id {estado}
    GW->>C: updateEstado(id, UpdateEstadoCanchaDto)
    C->>S: updateEstado(id, dto)
    S->>DB: SELECT cancha
    alt no existe
        S-->>Cliente: 404 Not Found
    else estado inactivo (mantenimiento / fuera_servicio)
        S->>T: GET /reservas?canchaId=&desde=<hoy>
        alt api-turnos no responde
            S-->>Cliente: 503 Service Unavailable
        else hay reservas pendientes/confirmadas a futuro
            S-->>Cliente: 409 Conflict
        else sin reservas activas
            S->>DB: UPDATE canchas SET estado
            S-->>Cliente: 200 cancha actualizada
        end
    else estado = disponible
        S->>DB: UPDATE canchas SET estado
        S-->>Cliente: 200 cancha actualizada
    end
```

### `DELETE /canchas/:id`

Misma verificación que el `PATCH` a estado inactivo: no se borra una cancha con reservas activas a
futuro (rechazo **409**).

```mermaid
sequenceDiagram
    actor Cliente
    participant GW as Gateway
    participant C as CanchasController
    participant S as CanchasService
    participant DB as PostgreSQL
    participant T as api-turnos :3003

    Cliente->>GW: DELETE /canchas/:id
    GW->>C: remove(id)
    C->>S: remove(id)
    S->>DB: SELECT cancha
    alt no existe
        S-->>Cliente: 404 Not Found
    else existe
        S->>T: GET /reservas?canchaId=&desde=<hoy>
        alt api-turnos no responde
            S-->>Cliente: 503 Service Unavailable
        else hay reservas pendientes/confirmadas a futuro
            S-->>Cliente: 409 Conflict
        else sin reservas activas
            S->>DB: DELETE canchas
            S-->>Cliente: 204 No Content
        end
    end
```

---

### `POST /canchas/chat`  (chatbot con IA)

Ruta **pública** con token opcional. Body: `{ mensaje (≤300), lat?, lng?, historial?[≤10] }`; cada
mensaje del historial puede traer las canchas que mostró (`{ id, nombre }`) para que el modelo
resuelva seguimientos como *"reservame la segunda"*.

Respuesta: `{ respuesta, canchas[], accionPendiente | null, enAlcance, generadoConIa }`.

**Herramientas que Gemini puede pedir** (las ejecuta `ChatCanchasService`; los datos salen siempre de
la BD o de api-turnos):

| Herramienta | Qué hace | Fuente |
|-------------|----------|--------|
| `buscar_canchas` | Filtra por formato (5/7/11), techada, zona (validada contra las zonas reales) o nombre; ordena por distancia (Haversine). Con `fecha`+`horaInicio`+`horaFin` devuelve solo las **libres** (máx. 5) | BD + `GET /disponibilidad` |
| `ver_disponibilidad` | Rangos libres (≥ 1 h) de una cancha en una fecha, sin horas ya pasadas | `GET /disponibilidad` |
| `ubicar_lugar` | Convierte "cerca de Plaza Italia" en coordenadas y las usa como origen | Nominatim |
| `proponer_reserva` | Valida la franja (1–3 h, 08:00–23:00, futura, sin solapamiento) y arma la `accionPendiente` con precio estimado. **No crea nada** | BD + `GET /disponibilidad` |
| `rechazar_fuera_de_alcance` | Marca el mensaje como fuera de tema o intento de cambiar las instrucciones | — |

```mermaid
sequenceDiagram
    actor Usuario
    participant FE as Front (useChatCanchas)
    participant GW as Gateway
    participant C as CanchasController
    participant S as ChatCanchasService
    participant DB as PostgreSQL
    participant G as Gemini
    participant T as api-turnos
    participant N as Nominatim

    Usuario->>FE: "una de 5 cerca de Plaza Italia mañana 20 a 21"
    FE->>FE: pide ubicación GPS (opcional)
    FE->>GW: POST /canchas/chat {mensaje, lat?, lng?, historial} (+ Bearer opcional)
    GW->>GW: ruta pública: si el JWT verifica, inyecta x-user-rol / x-cliente-id
    GW->>C: chat(dto, clienteId?)
    C->>S: chat(dto, clienteId si rol = cliente)
    S->>DB: SELECT canchas WHERE estado = 'disponible'
    loop hasta 6 pasos (function calling)
        S->>G: generateContent(systemInstruction, contents, functionDeclarations)
        alt Gemini pide herramientas
            G-->>S: functionCall(s)
            opt ubicar_lugar
                S->>N: GET /search?q=lugar (cola 1 req/s, caché)
                N-->>S: lat, lng
            end
            opt buscar_canchas con franja / ver_disponibilidad / proponer_reserva
                S->>T: GET /disponibilidad?canchaId=&fecha=
                T-->>S: ocupados[]
            end
            S->>S: ejecuta la herramienta sobre los datos reales
            S->>G: functionResponse(resultado)
        else Gemini responde texto
            G-->>S: texto final
        end
    end
    alt Gemini no disponible (sin key, error o timeout)
        S->>S: responderSinIa(): palabras clave → canchas, sin reservas
        S-->>FE: 201 {respuesta, canchas, accionPendiente: null, generadoConIa: false}
    else fuera de alcance
        S-->>FE: 201 {respuesta fija, canchas: [], enAlcance: false}
    else respuesta normal
        S-->>FE: 201 {respuesta, canchas[], accionPendiente?, generadoConIa: true}
    end
    FE-->>Usuario: mensaje + tarjetas de canchas (+ botón de reserva si hay accionPendiente)
```

#### Confirmación de la reserva propuesta (lado del front)

El modelo **nunca crea reservas ni ve contraseñas o datos de pago**. Si la respuesta trae una
`accionPendiente`, `ChatAccionReserva` muestra un botón y el resto se resuelve con los endpoints
normales del sistema, que revalidan todo:

```mermaid
sequenceDiagram
    actor Usuario
    participant FE as Front (ChatAccionReserva)
    participant GW as Gateway
    participant U as api-usuarios
    participant T as api-turnos
    participant P as api-pagos

    FE-->>Usuario: resumen {cancha, fecha, horario, precio estimado} + botón
    opt accionPendiente.requiereLogin = true
        Usuario->>FE: email + contraseña (formulario del chat, no pasa por la IA)
        FE->>GW: POST /auth/login
        GW->>U: login
        U-->>FE: 200 {access_token, usuario}
    end
    Usuario->>FE: Confirmar reserva
    FE->>GW: POST /reservas {canchaId, fecha, horaInicio, horaFin}
    GW->>T: create (revalida horario, solapamiento, cliente, precio)
    alt validación falla
        T-->>FE: 400 / 409 (el chat muestra el motivo)
    else OK
        T-->>FE: 201 reserva (pendiente, senaRequerida)
        Usuario->>FE: Pagar seña (método elegido)
        FE->>GW: POST /pagos {reservaId, monto: senaRequerida, metodoPago, tipoPago: seña}
        GW->>P: create
        P->>T: PATCH /reservas/:id {estado: confirmada}
        P-->>FE: 201 pago
    end
```

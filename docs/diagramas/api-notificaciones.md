# api-notificaciones :3005

Microservicio de **notificaciones por mail** de las reservas. Le avisa al cliente y a la cancha
cuando una reserva se crea, se confirma o se cancela.

- **Sin base de datos:** recibe en el body todo lo que necesita para armar el mail (api-turnos
  consulta los datos del cliente y de la cancha a sus dueños antes de llamarlo).
- **Sin ruta en el gateway:** no es accesible desde el frontend; **solo lo llama api-turnos**
  (`NotificacionesClient`), con el header `x-internal-secret`.
- Servicio externo: un **servidor SMTP** (Gmail con contraseña de aplicación, Brevo, etc.) vía
  `nodemailer`. Para pruebas locales, **Mailpit** (`docker compose --profile dev up -d mailpit`,
  bandeja en http://localhost:8025).
- Variables de entorno: `PORT`, `INTERNAL_SECRET`, `SMTP_HOST` (vacío = solo loguea, no envía),
  `SMTP_PORT` (587), `SMTP_SECURE` (`true` solo para el puerto 465), `SMTP_USER`, `SMTP_PASS`,
  `MAIL_FROM`, `FRONTEND_URL` (link "ver mis reservas" en el mail del cliente).
- Seguridad: `InternalAuthGuard` global → **403** si la request no trae `x-internal-secret`.
  Exentos: `OPTIONS` y `GET /health`. Todo dato que viene del usuario (nombres, razón de
  cancelación) se **escapa** antes de insertarlo en el HTML del mail. El log no guarda
  destinatarios ni contenido.

## Endpoints

| Método | URL | Éxito | Descripción |
|--------|-----|-------|-------------|
| POST | `/notificaciones/reservas` | 202 | Envía los mails de un evento de reserva |

> **202 Accepted** porque es un aviso, no una entidad persistida. El cuerpo informa qué pasó con
> cada destinatario: `{ cliente, cancha }`, cada uno `enviado` · `sin_destinatario` ·
> `smtp_no_configurado` · `error`.

## Cuándo se dispara

| Evento | Origen en api-turnos | Mail al cliente | Mail a la cancha |
|--------|----------------------|-----------------|------------------|
| `creada` | `POST /reservas` | "Recibimos tu reserva" (falta pagar la seña) | "Nueva reserva (pendiente de seña)" |
| `confirmada` | `PATCH /reservas/:id` (p. ej. tras el pago de la seña) | "Tu reserva está confirmada" | "Reserva confirmada" |
| `cancelada` | `PATCH /reservas/:id` | "Tu reserva fue cancelada" (incluye la razón) | "Reserva cancelada" |

Solo se notifica si el estado **cambió de verdad** (un `PATCH` repetido no reenvía mails). Destinatarios:
`clientes.email` y `canchas.email_contacto`; si alguno falta o es inválido, ese mail se omite y el
otro se manda igual.

---

### `POST /notificaciones/reservas`

Body (`EventoReservaDto`):

```json
{
  "evento": "creada | confirmada | cancelada",
  "reserva": { "id": 1, "fecha": "2026-11-24", "horaInicio": "20:00", "horaFin": "21:00",
               "precioTotal": 30000, "senaRequerida": 9000, "razonCancelacion": null },
  "cancha":  { "nombre": "...", "descripcion": "...", "zona": "...", "emailContacto": "..." },
  "cliente": { "nombre": "...", "apellido": "...", "email": "...", "telefono": "..." }
}
```

```mermaid
sequenceDiagram
    participant T as api-turnos (NotificacionesClient)
    participant U as api-usuarios
    participant C as api-canchas
    participant NC as NotificacionesController
    participant NS as NotificacionesService
    participant M as MailService
    participant SMTP as Servidor SMTP

    Note over T: reserva ya guardada y respondida al usuario
    alt NOTIFICACIONES_URL vacía
        T->>T: no hace nada (función apagada)
    else configurada (fire-and-forget)
        par datos de sus dueños
            T->>C: GET /canchas/:id
        and
            T->>U: GET /clientes/:id
        end
        T->>NC: POST /notificaciones/reservas {evento, reserva, cancha, cliente}
        NC->>NS: notificarReserva(dto)
        par mail al cliente
            NS->>M: enviar(cliente.email, armarCorreo('cliente'))
        and mail a la cancha
            NS->>M: enviar(cancha.emailContacto, armarCorreo('cancha'))
        end
        alt destinatario vacío o inválido
            M-->>NS: sin_destinatario
        else SMTP_HOST vacío
            M-->>NS: smtp_no_configurado (solo loguea el asunto)
        else
            M->>SMTP: sendMail (html + texto)
            SMTP-->>M: ok / error
            M-->>NS: enviado | error
        end
        NS-->>T: 202 {cliente, cancha}
    end
    Note over T: cualquier error solo se loguea:<br/>la reserva nunca falla por un mail
```

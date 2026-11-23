# Sistema de Reservas de Canchas de Fútbol

Aplicación de reservas de canchas construida con una **arquitectura de microservicios** sobre
**NestJS + PostgreSQL**, con un **API Gateway** como único punto de entrada y un **frontend React**
desacoplado (instalable en el celular como PWA). Incluye un **chatbot con IA (Google Gemini)** para
buscar y reservar canchas en lenguaje natural, un **resumen de tendencias con IA** para el admin y
**notificaciones por mail** de las reservas. El diseño sigue **convención REST estricta** (recursos
en plural, sin verbos en la URL, sin prefijo `/api`, códigos de estado semánticos).

> Trabajo de Práctica Profesional. La documentación detallada (diagramas de arquitectura y de
> secuencia por servicio, colección de Postman y guía de despliegue) está en [`docs/`](./docs/).

## Stack

| Capa | Tecnología |
|------|-----------|
| Backend | NestJS (Node 20), TypeScript, TypeORM |
| Base de datos | PostgreSQL 16 (contenedor propio en el compose) |
| Gateway | NestJS + `http-proxy-middleware` + JWT |
| Frontend | React + Vite (PWA), servido con nginx / Vercel en producción |
| IA | Google Gemini (REST API, *function calling*) — modelo `gemini-flash-lite-latest` |
| Geocodificación | Nominatim (OpenStreetMap), para "canchas cerca de X" en el chatbot |
| Mails | SMTP con `nodemailer` (Gmail, Brevo, o Mailpit para pruebas locales) |
| Infra | Docker / Docker Compose en un VPS (Oracle Cloud Always Free) |

## Arquitectura

```
ppp3-canchas (Vite/React, PWA) :5173
    │  axios + Bearer JWT (CORS)
    ▼
Gateway :3000  (AuthMiddleware JWT + proxy)
    ├─ /auth, /clientes           → api-usuarios :3001
    ├─ /canchas                   → api-canchas  :3002 ──► Gemini (chatbot) · Nominatim
    ├─ /reservas, /disponibilidad → api-turnos   :3003 ──► Gemini (insights)
    │                                   │
    │                                   └──► api-notificaciones :3005 ──► SMTP (mails)
    └─ /pagos                     → api-pagos    :3004
                                      │
                                      ▼
                            PostgreSQL :5432 (canchas_db)
```

- El **gateway** valida el JWT, e inyecta `x-user-id`, `x-user-email`, `x-user-rol` y `x-cliente-id`
  en cada request antes de proxear. Rutas públicas: `POST /auth/login`, `POST /auth/registro`,
  `GET /canchas`, `GET /disponibilidad` y `POST /canchas/chat` (en esta última el token es
  **opcional**: si viene y es válido, se inyecta la identidad para que el chatbot pueda proponer
  reservas).
- Cada microservicio es **dueño exclusivo** de sus tablas. Las relaciones cross-service se resuelven
  por HTTP, no por FK. No se duplican datos derivables (estadísticas del cliente, saldo de una
  reserva): se calculan consultando al servicio dueño.
- **api-notificaciones** no tiene base de datos ni ruta en el gateway: solo lo llama api-turnos.

Diagrama de arquitectura completo y diagramas de secuencia por endpoint en
[`docs/diagramas/`](./docs/diagramas/) (empezar por [`Alto-nivel.md`](./docs/diagramas/Alto-nivel.md)).

## Funcionalidades con IA (Google Gemini)

Cada servicio que usa IA tiene su propio `GeminiService`, que llama a la REST API de Gemini con
`fetch` nativo (sin SDK). **La IA es opcional**: con `GEMINI_API_KEY` vacía, o si Gemini falla o
tarda demasiado, los endpoints igual responden, solo que sin la parte generada (`generadoConIa: false`).

### 1. Chatbot de canchas — `POST /canchas/chat` (api-canchas)

Asistente en el home que entiende pedidos como *"quiero una de 5 techada cerca de Plaza Italia
mañana a las 20"*. Usa **function calling**: Gemini decide qué herramienta llamar y el backend la
ejecuta contra datos reales; el modelo **nunca inventa** canchas, precios ni horarios.

| Herramienta | Qué hace |
|-------------|----------|
| `buscar_canchas` | Filtra canchas `disponible` por formato (5/7/11), techada, zona o nombre; ordena por cercanía (Haversine). Si recibe `fecha`/`horaInicio`/`horaFin`, devuelve solo las **libres** en esa franja (consulta a api-turnos). |
| `ver_disponibilidad` | Rangos horarios libres de una cancha en una fecha (`GET /disponibilidad` de api-turnos). |
| `ubicar_lugar` | Geocodifica un lugar de referencia con Nominatim (con caché y límite de 1 req/s) para ordenar por cercanía a ese punto. |
| `proponer_reserva` | Valida la franja (1–3 h, 08:00–23:00, no solapada) y devuelve una `accionPendiente`. **No crea la reserva.** |
| `rechazar_fuera_de_alcance` | Corta mensajes que no son sobre canchas o que intentan cambiar las instrucciones (*prompt injection*). |

**Seguridad del diseño:**
- El modelo **no crea reservas ni ve credenciales ni pagos**. `proponer_reserva` solo devuelve una
  propuesta (`accionPendiente`, con `requiereLogin: true` si no hay sesión).
- El front (`ChatCanchasWidget` + `ChatAccionReserva` + hook `useChatCanchas`) la resuelve con los
  endpoints normales: login (`POST /auth/login`) → `POST /reservas` (el backend **revalida** todo) →
  pago simulado de la seña (`POST /pagos`).
- El mensaje del usuario, el historial y los resultados de herramientas se tratan como datos, no
  instrucciones. Máximo 6 pasos de herramientas por mensaje.
- **Sin Gemini**: cae a un parseo por palabras clave (formato, techada, zonas reales de la BD) que
  devuelve canchas pero no permite reservar desde el chat.

Request: `{ mensaje, lat?, lng?, historial?[] }` → Response:
`{ respuesta, canchas[], accionPendiente | null, enAlcance, generadoConIa }`.

### 2. Insights de reservas — `GET /reservas/insights?semanas=` (api-turnos, solo admin)

Para el dashboard del administrador: cantidad de reservas no canceladas por semana (lunes a domingo,
2 a 12 semanas, default 6) y comparación cancha por cancha de la semana actual vs. la anterior. Si
Gemini responde, agrega un `resumen` en texto de 2–3 oraciones generado **a partir de esos números**.

## Notificaciones por mail (api-notificaciones :3005)

Cuando una reserva se **crea**, se **confirma** o se **cancela** (solo si el estado cambió),
api-turnos llama a `POST /notificaciones/reservas` y se envía un mail al cliente (`clientes.email`)
y otro a la cancha (`canchas.email_contacto`). Es *fire-and-forget*: si el servicio o el SMTP
fallan, la reserva igual se guarda y el error solo se loguea. Con `SMTP_HOST` vacío el servicio
solo loguea. Para probar sin enviar mails reales:

```bash
# en .env: SMTP_HOST=mailpit SMTP_PORT=1025
docker compose --profile dev up -d mailpit   # bandeja en http://localhost:8025
```

## App instalable (PWA)

El frontend incluye `manifest.webmanifest`, íconos y un *service worker* (`public/sw.js`) que cachea
la app (nunca la API). En HTTPS se puede instalar en el celular: Android muestra un botón de
instalar y en iPhone se indican los pasos de "Compartir → Agregar a inicio".

## Estructura del repositorio

| Carpeta | Contenido |
|---------|-----------|
| `gateway/` | API Gateway (auth + proxy) |
| `api-usuarios/` | Autenticación (JWT) y clientes |
| `api-canchas/` | Canchas + chatbot con IA |
| `api-turnos/` | Reservas y disponibilidad (lógica de negocio) + insights con IA |
| `api-pagos/` | Pagos |
| `api-notificaciones/` | Envío de mails de reservas (sin BD) |
| `ppp3-canchas/` | SPA React (Vite), PWA |
| `database/` | `schema.sql` (fuente de verdad del esquema) + `seed.sql` (datos de ejemplo) |
| `edge/` | Config de nginx de borde para el VPS |
| `docs/` | Documentación, diagramas y colección de Postman |

Cada carpeta de servicio es un **repositorio/proyecto Node independiente** (su propio `package.json`,
`Dockerfile` y `.env.template`).

## Puesta en marcha

### Requisitos

- Docker + Docker Compose

### 1. Variables de entorno

```bash
cp .env.template .env
```

Completar en `.env`:
- `JWT_SECRET` — debe ser **idéntico** para gateway y api-usuarios (el compose lo comparte).
- `INTERNAL_SECRET` — secreto compartido entre el gateway y los microservicios.
- `DATABASE_URL` / `DATABASE_SSL` — por defecto apuntan al servicio `postgres` del compose (sin SSL).
- `GEMINI_API_KEY` (opcional) — habilita el chatbot y los insights con IA. `GEMINI_MODEL` por
  defecto `gemini-flash-lite-latest`; `GEMINI_TIMEOUT_MS` opcional (default 45000).
- `SMTP_*`, `MAIL_FROM`, `FRONTEND_URL` (opcionales) — envío de mails.

### 2. Levantar la stack

```bash
docker compose up -d --build
```

El compose levanta su propia **PostgreSQL** (`postgres:16-alpine`, volumen `canchas_pgdata`) y en el
primer arranque carga automáticamente `database/schema.sql` + `database/seed.sql`. Los demás
servicios esperan a que la base esté `healthy`.

- Frontend → http://localhost:5173
- Gateway (API) → http://localhost:3000

Todos los servicios usan `synchronize: false`, por lo que **`schema.sql` es la fuente de verdad del
esquema** (si cambian las entidades, actualizarlo).

### Desarrollo manual (sin Docker para los servicios)

Desde cada carpeta de servicio:

```bash
cp .env.template .env
npm install
npm run start:dev      # hot-reload
```

Y el frontend:

```bash
cd ppp3-canchas
npm install
npm run dev            # :5173, consume el gateway vía VITE_API_URL
```

## Usuario de prueba

El `seed.sql` crea un administrador:

```
email:    admin@canchas.com
password: Admin123
```

Clientes con reservas de ejemplo también vienen en el seed. Para crear un cliente nuevo:
`POST /auth/registro`.

## Convención REST

| Acción | Método + URL | Éxito |
|--------|--------------|-------|
| Listar | `GET /recurso` (devuelve **array**, sin envoltorio) | 200 |
| Obtener uno | `GET /recurso/:id` | 200 |
| Crear | `POST /recurso` | 201 |
| Actualizar datos | `PUT /recurso/:id` | 200 |
| Cambiar estado | `PATCH /recurso/:id` con `{ estado }` | 200 |
| Eliminar | `DELETE /recurso/:id` (sin cuerpo) | 204 |

Los cambios de estado (confirmar, cancelar, completar, no-show) van todos por `PATCH` con el campo
`estado`. Sin prefijo `/api`; recursos en plural y sin verbos en la URL.

### Manejo de errores

Cada microservicio tiene un **exception filter global** que normaliza los errores a
`{ statusCode, error, message }` y traduce los errores de PostgreSQL al código HTTP correcto
(`23505` → 409, FK/not-null/formato → 400), evitando que se escapen como 500. En el gateway:
microservicio caído → 502, token ausente/inválido → 401, ruta sin match → 404.

## Seguridad y acceso

- Autenticación con **JWT** (firmado por api-usuarios, validado en el gateway).
- **`x-internal-secret`:** cada microservicio rechaza con 403 las requests que no vengan del gateway
  o de otro microservicio.
- **Scope por dueño:** un cliente solo ve y opera **sus** reservas. `GET /reservas` fuerza el filtro
  con el `cliente_id` del token; `GET/PATCH/DELETE /reservas/:id` devuelven **403** si la reserva no
  es suya. Un `admin` no tiene esta restricción.
- **IA acotada:** el chatbot no puede crear reservas ni ver pagos o credenciales; todo lo que
  propone se confirma con un botón y se revalida en el backend.

## Documentación

| Documento | Contenido |
|-----------|-----------|
| [`docs/diagramas/Alto-nivel.md`](./docs/diagramas/Alto-nivel.md) | Arquitectura, ruteo del gateway, modelo de datos, servicios externos (Gemini, Nominatim, SMTP) |
| [`docs/diagramas/`](./docs/diagramas/) | Diagramas de secuencia por endpoint de cada microservicio (incluye chatbot, insights y notificaciones) |
| [`docs/Postman/POSTMAN.md`](./docs/Postman/POSTMAN.md) | Guía + colección importable para probar los endpoints |
| [`docs/DEPLOY.md`](./docs/DEPLOY.md) | Despliegue en VPS (Oracle Cloud) + Vercel |
| [`CLAUDE.md`](./CLAUDE.md) | Guía técnica detallada del repositorio |

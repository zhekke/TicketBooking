# TicketBooking

API REST para crear eventos y vender sus entradas, pensada para que otros servicios se integren mediante API keys. La autenticación de los usuarios finales es responsabilidad de cada integrador.

> **Estado:** en desarrollo. De momento están la estructura de carpetas, PostgreSQL y la configuración de Prisma. Todavía no hay API que arrancar.

## Stack

- PostgreSQL 18 (en Docker)
- NestJS 12, en módulos ES (ESM)
- Prisma 7.10.1
- Monolito modular en `src/modules`

## Requisitos

- Node.js 20.19+, 22.12+ o 24+
- Docker con Docker Compose v2

## Primera vez

1. Instala las dependencias con las versiones del lockfile:

   ```bash
   npm ci
   ```

2. Crea tu archivo de entorno:

   ```bash
   cp .env.example .env
   ```

   Cambia la contraseña en `POSTGRES_PASSWORD` **y** en `DATABASE_URL`. Sin `.env`, los comandos de Prisma y Docker Compose fallan.

3. Levanta PostgreSQL y espera a que esté listo:

   ```bash
   npm run db:up
   ```

4. Aplica las migraciones y genera el cliente de Prisma:

   ```bash
   npm run db:migrate
   npm run db:generate
   ```

   El cliente se genera en `src/shared/database/generated`, que no se sube a Git.

## Día a día

| Qué | Comando |
|---|---|
| Levantar la base de datos | `npm run db:up` |
| Ver su estado | `docker compose ps` |
| Ver los logs | `docker compose logs -f postgres` |
| Abrir una consola SQL | `docker compose exec postgres psql -U ticketbooking -d ticketbooking` |
| Pararla (conserva los datos) | `npm run db:down` |
| Pararla y **borrar todos los datos** | `docker compose down -v` |
| Explorar los datos en el navegador | `npm run db:studio` |

La base de datos escucha en `localhost:5433`.

## Migraciones

Los modelos se definen en `prisma/schema.prisma`. En Prisma 7, `migrate dev` **no** regenera el cliente: ejecuta `npm run db:generate` después de cada cambio.

### Crear y aplicar una migración

```bash
npm run db:migrate -- --name nombre_del_cambio
npm run db:generate
```

Sube a Git la carpeta `prisma/migrations`.

### Editar el SQL antes de aplicarla

Sirve, por ejemplo, para añadir restricciones `CHECK`, que el esquema de Prisma no permite declarar.

```bash
npm run db:migrate -- --create-only --name nombre_del_cambio
# edita prisma/migrations/<fecha>_nombre_del_cambio/migration.sql
npm run db:migrate
```

### Otros comandos

| Qué | Comando |
|---|---|
| Ver el estado de las migraciones | `npx prisma migrate status` |
| Aplicar las pendientes (CI y producción) | `npx prisma migrate deploy` |
| Rehacer la base de datos, **borrando los datos** | `npx prisma migrate reset` |

No uses `migrate dev` ni `migrate reset` en producción.

## Build

```bash
npm run build
```

Genera el cliente de Prisma y compila `src` en `dist/`. Necesita `.env`. Todavía no hay una aplicación que arrancar: de momento solo se compila el cliente generado.

## Problemas frecuentes

- **`Cannot resolve environment variable: DATABASE_URL`**: falta el archivo `.env`.
- **El puerto 5433 está ocupado**: cambia `POSTGRES_PORT` y el puerto de `DATABASE_URL`.
- **Error de autenticación tras cambiar la contraseña**: el volumen conserva la anterior. Si no te importa perder los datos, ejecuta `docker compose down -v` y vuelve a levantarlo.

## Licencia

[MIT](LICENSE)

# Deploy

Guía para publicar AgroApp: frontend en Vercel, backend en Render y base de datos en cualquier MySQL 8.

> **Estado.** La demo pública está fuera de servicio. La base estaba en el plan gratuito de MySQL de Aiven, que el proveedor dio de baja en diciembre de 2026, y solo tenía datos de demostración. Para probar la app en local, ver [instalacion.md](instalacion.md).

En los ejemplos, `<app>` y `<api>` son las direcciones que asignan Vercel y Render.

## 1. Base de datos (MySQL 8)

1. Crear una base MySQL 8 en el proveedor elegido y copiar su URL de conexión (`mysql://<usuario>:<contraseña>@<host>:<puerto>/<base>`). Si exige SSL, se agrega el parámetro que indique el proveedor; en Aiven era `?ssl-mode=REQUIRED`.
2. Aplicar migraciones y seed desde una máquina local, pasando la URL solo para ese comando (así el `.env` local sigue apuntando a Docker):

```bash
DATABASE_URL="mysql://<usuario>:<contraseña>@<host>:<puerto>/<base>" pnpm db:deploy
DATABASE_URL="mysql://<usuario>:<contraseña>@<host>:<puerto>/<base>" pnpm db:seed
```

En PowerShell:

```powershell
$env:DATABASE_URL="mysql://<usuario>:<contraseña>@<host>:<puerto>/<base>"; pnpm db:deploy; pnpm db:seed; Remove-Item Env:DATABASE_URL
```

> **Cambiar las contraseñas del seed.** El seed hace falta porque carga los roles y los catálogos, pero también crea usuarios de prueba, incluido un administrador, con contraseñas públicas en este repositorio. En una base publicada hay que cambiarlas antes de abrir la app.

### Recrear la base desde cero

El rediseño de septiembre de 2026 reemplazó las migraciones anteriores por una única migración `0001_init`. Una base creada con las migraciones viejas no se puede migrar hacia adelante: hay que vaciarla y volver a aplicar. Como no hay datos reales, es seguro. Con el cliente `mysql`:

```sql
SET FOREIGN_KEY_CHECKS = 0;
DROP TABLE IF EXISTS _prisma_migrations, admin_profile, campo, categoria, cliente_profile, insumo, localidad, precio,
  prestamista_profile, provincia, roles, servicio, solicitud, solicitud_insumo, user_roles, users, valoracion,
  productor_profile, contratista_profile;
SET FOREIGN_KEY_CHECKS = 1;
```

Después, `pnpm db:deploy` y `pnpm db:seed` como arriba.

> `packages/database/.env` lo lee Prisma CLI **y** el backend en desarrollo (si no existe `apps/server/.env`). Dejarlo apuntando a la base local de Docker; la URL de producción va solo en Render y en los comandos puntuales de arriba.

## 2. Backend (Render)

Opción A, con blueprint: **New → Blueprint**, elegir el repo; Render lee `render.yaml` de la raíz y crea el servicio `agroapp-api`. Luego cargar a mano `DATABASE_URL` (marcada `sync: false`).

Opción B, a mano (**New → Web Service**):

| Campo | Valor |
|:-|:-|
| Root directory | *(vacío, raíz del monorepo)* |
| Runtime | Node |
| Build command | `corepack enable && pnpm install --frozen-lockfile --prod=false && pnpm --filter @repo/db build && pnpm --filter server build` |
| Start command | `node apps/server/dist/index.js` |
| Health check path | `/health` |

Variables de entorno:

| Variable | Valor |
|:-|:-|
| `NODE_ENV` | `production` |
| `NODE_VERSION` | `22` |
| `DATABASE_URL` | URL de conexión de la base (§ 1) |
| `JWT_SECRET` | cadena aleatoria larga (Render → *Generate*) |
| `JWT_EXPIRES_IN` | `8h` |
| `CORS_ORIGIN` | `https://<app>` |
| `SUPABASE_URL` | Project URL de Supabase (ver § Supabase Storage abajo) |
| `SUPABASE_SECRET_KEY` | Secret key de Supabase (nunca la `publishable`/`anon`) |
| `SUPABASE_BUCKET` | `avatars` (opcional; es el valor por defecto) |

`PORT` la define Render.

> Plan free: el servicio se duerme tras 15 minutos sin tráfico y la primera request tarda ~30 s.

> Las tres variables de Supabase son solo para la foto de perfil (`POST/DELETE /auth/me/foto`): sin ellas, ese endpoint responde 500 pero el resto de la app funciona igual.

### Supabase Storage (fotos de perfil)

La foto de perfil de productores y contratistas se guarda en un bucket de [Supabase Storage](https://supabase.com) (bucket `avatars`: público, 5 MB máximo, acepta `image/jpeg`, `image/png` e `image/webp`); la base de datos solo guarda la URL pública (`users.foto_url`). Con el bucket creado:

1. **Settings → API** del proyecto de Supabase: copiar la **Project URL** (`SUPABASE_URL`) y la **secret key** (`SUPABASE_SECRET_KEY` — no la `publishable`/`anon`, esa es la que se puede exponer al cliente y esta no).
2. Cargar esas dos variables (más `SUPABASE_BUCKET=avatars`, opcional) en Render como se detalla arriba, y redesplegar el servicio.
3. No hace falta nada en Vercel: el frontend nunca habla con Supabase directamente, solo con el backend.

## 3. Frontend (Vercel)

| Campo | Valor |
|:-|:-|
| Framework preset | Vite |
| Root directory | `apps/web` |
| Build command | `pnpm build` |
| Output directory | `dist` |

Variable de entorno (Production y Preview): `VITE_API_URL=https://<api>`. `apps/web/vercel.json` tiene el rewrite SPA.

## 4. Dominio propio (opcional)

No hace falta: la app funciona con las URLs de Vercel y Render. Para usar un dominio propio, agregarlo en Vercel (**Settings → Domains**) y en Render (**Settings → Custom domains**), crear los registros DNS que indica cada uno y sumar el dominio nuevo a `CORS_ORIGIN` en Render y a `VITE_API_URL` en Vercel.

## 5. Smoke test de producción

```bash
curl https://<api>/health
curl "https://<api>/contratistas?pageSize=1"
```

Desde el navegador: entrar a `https://<app>` como productor, abrir un servicio y solicitarlo; entrar como contratista y aceptarlo.

## Actualizar producción

- Cada push a `main` redeploya backend (Render) y frontend (Vercel). Si Render y Vercel apuntan a un fork, sincronizarlo primero.
- Si hay una migración nueva, correr `pnpm db:deploy` contra la base de producción **antes** del push.

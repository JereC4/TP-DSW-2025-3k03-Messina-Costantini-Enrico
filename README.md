# AgroApp

Plataforma que conecta **productores** agropecuarios con **contratistas** rurales: los contratistas publican servicios (siembra, cosecha, pulverización…) con precio por hectárea; los productores registran sus campos, buscan contratistas cercanos y solicitan servicios; el contratista acepta, rechaza o completa cada solicitud y el productor valora el trabajo.

Monorepo en TypeScript: API REST con Express, Prisma y MySQL, y frontend en React, con tres roles y tests unitarios, de integración y de punta a punta.

![Portada de AgroApp: presentación y servicios destacados con su precio por hectárea](docs/img/readme/portada.png)

Es un proyecto académico: el trabajo práctico de Desarrollo de Software (UTN FRRo, comisión 3k03, ciclo 2025). Los usuarios, campos y servicios que trae cargados son inventados.

**Para verla funcionando:** está el [video de demo](https://youtu.be/75eZeyoaFtY) (10:46), que recorre el circuito completo, o se levanta en local [con un solo comando](#ejecución-con-un-solo-comando-docker).

> La versión publicada está fuera de servicio desde diciembre de 2026, cuando el proveedor de la base de datos dio de baja su plan gratuito.

## Capturas

Tomadas en local con los datos de demostración.

| Catálogo de servicios | Confirmación de una solicitud |
|:-:|:-:|
| ![Catálogo con los servicios publicados, su contratista y su precio por hectárea](docs/img/readme/servicios.png) | ![Último paso de la solicitud: servicio por hectáreas más los insumos que aporta el contratista](docs/img/readme/solicitar.png) |
| **Solicitud recibida por el contratista** | **Panel del productor** |
| ![Detalle de una solicitud pendiente, con su estado, los insumos, los importes y los botones para aceptar o rechazar](docs/img/readme/solicitud.png) | ![Panel del productor con sus solicitudes, lo invertido por mes y los próximos trabajos](docs/img/readme/panel-productor.png) |

## Cómo funciona

El contratista publica un servicio con su precio por hectárea. El productor elige un campo, las hectáreas, las fechas y los insumos, y el sistema calcula los importes. Desde ahí, la solicitud sigue este recorrido:

```mermaid
stateDiagram-v2
    [*] --> pendiente : productor solicita
    pendiente --> aceptada : contratista acepta
    pendiente --> rechazada : contratista rechaza (motivo)
    pendiente --> cancelada : productor cancela (motivo)
    aceptada --> completada : contratista completa
    aceptada --> cancelada : cancela cualquiera de los dos (motivo)
    completada --> valorada : productor valora (1 vez)
```

| Rol | Qué puede hacer |
|:-|:-|
| **Productor** | Registra sus campos con ubicación en el mapa, busca contratistas por cercanía, solicita servicios y valora los trabajos terminados |
| **Contratista** | Publica servicios con historial de precios, acepta, rechaza o completa solicitudes y ve su reputación y sus próximos trabajos |
| **Administrador** | Gestiona usuarios y catálogos, y otorga la insignia de contratista verificado |

## Links
* [Video de demo](docs/video.md) y [guion](docs/video-guion.md)
* [Documentación](docs/README.md) — modelo, instalación, API, tests, deploy, minutas
* [Propuesta del TP](proposal.md)
* [Guía detallada de instalación](docs/instalacion.md)

## Stack
Monorepo **pnpm + Turborepo**. Backend **Node + Express 5 + TypeScript + Prisma + MySQL** (`apps/server`). Frontend **React 18 + Vite + Tailwind + Framer Motion** (`apps/web`). Schema y migraciones en `packages/database`.

Tests con **Vitest**, **Supertest** y **Playwright**: 114 de backend, 24 de componentes y 4 de punta a punta ([evidencia](docs/tests/evidencia.md)). La API se documenta con OpenAPI, generado desde los mismos schemas de Zod que validan cada request.

## Decisiones técnicas

**El precio nunca viene del cliente.** En una versión anterior el frontend mandaba el precio de cada insumo y el servidor lo multiplicaba tal cual, así que un productor podía pedir gasoil a $1. Ahora sale siempre del catálogo y queda guardado en la solicitud, y los importes no se pueden manipular desde afuera ([hallazgo 1 de la auditoría](docs/auditoria.md#1-el-comprador-fijaba-el-precio-de-los-insumos-del-vendedor)).

**El token no lleva los permisos.** El JWT identifica solo al usuario, y los roles se leen de la base en cada request. Cuesta una consulta más, pero si un administrador le quita un rol a alguien, el cambio vale desde la petición siguiente y no cuando vence el token ([hallazgo 4](docs/auditoria.md#4-los-permisos-viajaban-dentro-del-token-y-no-se-revalidaban)).

**Cada cambio de estado se guarda junto con su historial.** El evento y el aviso a la otra parte se escriben en la misma transacción que el cambio, para que no pueda existir una transición sin su registro ([modelo](docs/modelo.md#historial-de-la-solicitud)).

**La distancia se calcula en la aplicación, no en SQL.** Hacerlo en la base obligaba a duplicar en SQL crudo un filtro que ya estaba escrito como consulta tipada sobre cuatro tablas. El límite está documentado: con más volumen correspondería llevarlo a la base con un índice espacial ([minuta](docs/minutas/2026-09-12.md)).

Lo que falta resolver antes de volver a publicarla está en [docs/pendientes.md](docs/pendientes.md).

## Ejecución con un solo comando (Docker)

Con Docker Desktop instalado, para ver la aplicación completa funcionando:

```bash
docker compose up --build
```

Levanta MySQL, aplica las migraciones, carga los datos de demostración y deja backend y frontend
andando en http://localhost:8080 y http://localhost:3000 (Swagger en `/docs`). Detalle en [docs/instalacion.md](docs/instalacion.md).

## Instalación y ejecución local (desarrollo)

### Requisitos
* Node.js 20 o superior
* pnpm 8 o superior (`npm i -g pnpm`)
* Docker (para la base MySQL) o un MySQL 8 accesible

### 1. Base de datos
```bash
docker run -d --name agroapp-mysql -p 3307:3306 \
  -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=agro-dsw \
  -e MYSQL_USER=agro-dsw -e MYSQL_PASSWORD=agro-dsw \
  percona/percona-server:8.0
```

### 2. Variables de entorno
Copiar cada `.env.example` a `.env` y completar:
```bash
cp packages/database/.env.example packages/database/.env
cp apps/server/.env.example apps/server/.env
cp apps/web/.env.example apps/web/.env
```

### 3. Instalar, migrar y cargar datos demo
```bash
pnpm install
pnpm --filter @repo/db build   # genera el cliente de Prisma (sin esto falla el seed)
pnpm db:migrate     # crea las tablas
pnpm db:seed        # roles, provincias, categorías, insumos, usuarios demo, campos, servicios, solicitudes y valoraciones
```

### 4. Levantar
```bash
pnpm dev            # backend en http://localhost:3000, frontend en http://localhost:5173
```

### 5. Tests
```bash
pnpm test                      # backend (unitarios + integración) y frontend (componentes)
pnpm --filter web test:e2e     # Playwright (la primera vez: pnpm --filter web exec playwright install chromium)
```

## Usuarios de prueba
`pnpm db:seed` (y `docker compose up`) crea usuarios de los tres roles para probar la app en local. Están en [docs/instalacion.md](docs/instalacion.md#6-usuarios-de-prueba). Son solo para uso local.

## Scripts útiles
| Comando | Qué hace |
|:-|:-|
| `pnpm dev` | server + web en modo desarrollo |
| `pnpm build` | build de todos los paquetes |
| `pnpm test` | tests de todos los paquetes |
| `pnpm db:migrate` | `prisma migrate dev` (desarrollo) |
| `pnpm db:deploy` | `prisma migrate deploy` (producción) |
| `pnpm db:seed` | carga datos iniciales (idempotente) |
| `pnpm --filter server docs:export` | regenera `docs/api/openapi.json` |

## Integrantes
* Jeremías Costantini
* Tiziano Leonel Messina

Quién hizo cada parte: [docs/tracking.md](docs/tracking.md).

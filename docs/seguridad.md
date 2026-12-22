# Seguridad, autenticación/autorización y validación

Referencia técnica del estado actual de AgroApp en estos tres ejes, pensada como base para
desarrollos nuevos: qué patrón ya existe y hay que seguir, qué está mal y cómo se corrige. No es
una repetición de [`auditoria.md`](auditoria.md) (esa es una auditoría de *coherencia de negocio*
ya cerrada en 2026); esto es el estado vigente al **22 de diciembre de 2026**, e incorpora la
devolución de la cátedra (12 issues de GitHub, `#32`–`#43`, creados el 28/11/2026 sobre el commit
`5530861`) que a esta fecha **siguen sin implementarse**.

Convención: cada punto cita archivo y, cuando ayuda, línea aproximada, para ir directo al código.

---

## 1. Autenticación

### 1.1 Cómo funciona hoy

- **Login** (`apps/server/src/modules/auth/auth.service.ts`): compara la contraseña contra el hash
  guardado con **bcrypt** (hashing lento a propósito + salt único por usuario, para encarecer
  fuerza bruta y evitar que contraseñas iguales den el mismo hash). Nunca se guarda ni se devuelve
  la contraseña en texto plano, ni `password_hash` en ninguna respuesta (`publicUserSelect` /
  `contactUserSelect`, `core/db/selects.ts`, no lo incluyen; hay un test que lo verifica).
- Si el login es correcto, se firma un **JWT** (`core/auth/jwt.ts`) con `JWT_SECRET`, que expira en
  `JWT_EXPIRES_IN` (8 h por defecto). **El payload lleva solo el `sub` (id del usuario)** — nada de
  roles, nada de datos personales. Esto es deliberado: ver 1.2.
- El mismo mensaje de error (`INVALID_CREDENTIALS`) se usa tanto si el email no existe como si la
  contraseña es incorrecta — no revela qué emails están registrados.
- `JWT_SECRET` es obligatorio en producción: si `NODE_ENV=production` y sigue en el valor de
  desarrollo, la app **no arranca** (`core/config/env.ts`). Es un patrón de **fail-closed**
  (fallar cerrado) que conviene replicar en otras variables sensibles — ver 3.1.

### 1.2 Por qué el JWT solo lleva el id

En cada request, `requireAuth` (`core/auth/middleware.ts`) decodifica el JWT, y **vuelve a leer el
usuario y sus roles actuales desde la base** (`loadAuthUser`), en vez de confiar en lo que diga el
token. Esto tiene un costo (una consulta extra por request) pero una ventaja de seguridad real: si
un admin le revoca un rol a alguien, o lo da de baja, el efecto es **inmediato** en la próxima
request — no hay que esperar a que venza un token viejo con permisos desactualizados.

**Para desarrollos nuevos:** cualquier dato que determine permisos (roles, flags de
verificado/activo, etc.) tiene que leerse así, de la base, nunca confiado desde el token.

### 1.3 Limitación conocida: cambiar la contraseña no invalida sesiones viejas (issue #36)

Como el JWT no lleva más que el id y no vence hasta las 8 horas, **cambiar la contraseña no
invalida los tokens ya emitidos**. Si alguien cambia la clave porque sospecha que le robaron la
sesión, la sesión robada sigue siendo válida hasta que expire sola.

**Solución recomendada (no implementada):** agregar una columna `token_version` o
`password_changed_at` en `users`, incluirla en el payload del JWT, y que `requireAuth` rechace un
token cuya versión no coincida con la actual — mismo patrón que ya usa el proyecto para releer
roles en cada request (1.2), aplicado a una versión de credencial en vez de solo al id.

### 1.4 Dónde vive el token en el frontend, y su riesgo (issue #38)

El token y el **objeto de usuario completo** (incluye email, teléfono, domicilio, CUIL/CUIT) se
guardan en `localStorage` (`apps/web/src/api/base.ts`, `apps/web/src/auth/AuthContext.tsx`).
Cualquier JavaScript que corra en la página —incluido el de una vulnerabilidad XSS o una
dependencia de npm comprometida— puede leerlo. Está parcialmente mitigado (se revalida contra
`/auth/me` al cargar, logout automático ante un 401), pero sigue siendo más débil que una cookie.

**Solución recomendada (no implementada):** migrar el token a una cookie `HttpOnly; Secure;
SameSite` servida por el backend (impide que JavaScript la lea, aunque exige manejar CSRF aparte);
si se mantiene el esquema actual, al menos no persistir el objeto de usuario completo —solo lo
mínimo para pintar la UI— y pedir `/auth/me` para el resto.

**Para desarrollos nuevos:** no agregar más datos sensibles al objeto que se persiste en
`localStorage` (ni aunque parezca cómodo para evitar un fetch extra).

---

## 2. Autorización

### 2.1 Los tres middlewares, y cuándo usar cada uno

| Middleware | Pregunta que responde | Dónde |
|---|---|---|
| `requireAuth` | ¿Quién sos? (401 si no hay JWT válido) | `core/auth/middleware.ts` |
| `requireRole(...roles)` | ¿Tenés alguno de estos roles? (403 si no). **Siempre después de `requireAuth`** | idem |
| `assertOwnerOrAdmin(user, ownerId)` | ¿Sos dueño del recurso o admin? (403 si no) | idem |
| `optionalAuth` | Carga `req.user` si hay sesión, sigue anónimo si no | idem |

`requireRole` sin `requireAuth` antes responde 401 igual (chequea `req.user` existe), pero el
orden correcto en el router siempre es `requireAuth, requireRole(...)`.

### 2.2 Autorización a nivel de objeto — el punto que falla hoy (issue #34, el más serio)

Tener el rol correcto **no alcanza**: hay que verificar además que el recurso puntual que se pide
sea del usuario que lo pide (o que sea admin). El proyecto lo hace bien en varios lados
(`assertOwnerOrAdmin`, chequeos de dueño del campo al crear una solicitud — sección 3 de la guía de
defensa), pero **no** en `GET /contratistas?id_campo=N`
(`apps/server/src/modules/contratista/contratista.router.ts`, sin middleware de auth —
`contratista.service.ts` línea ~129 en adelante): el endpoint es público, acepta cualquier
`id_campo` sin chequear dueño, y la respuesta devuelve las coordenadas exactas del campo
(`cercania.origen`, línea ~213) cuando ese campo fue el origen de la búsqueda. Es un **IDOR**
(Insecure Direct Object Reference — referencia directa a un objeto sin validar que te pertenezca):
cualquiera que enumere ids de campo se entera de dónde están ubicados, exactamente la misma
información que el código **ya oculta a propósito** para los contratistas (`sinPuntoPrivado`,
línea ~102).

**Solución recomendada (no implementada):** exigir `requireAuth` en esa ruta y validar que
`id_campo` pertenezca al usuario (o sea admin) antes de usarlo como origen; como defensa adicional,
nunca devolver las coordenadas de origen en la respuesta, solo la distancia ya calculada.

**Regla general para desarrollos nuevos:** *todo* endpoint que reciba un id de un recurso ajeno al
usuario (`id_campo`, `id_solicitud`, etc.) en query/params/body tiene que verificar pertenencia, sin
excepción — no asumir que "está bien porque el front no lo deja elegir así", porque la API es
accesible directo con curl/Postman, de la UI no depende ninguna protección real (OWASP API Security
Top 10, categoría API1: Broken Object Level Authorization).

### 2.3 Privacidad por capas: dos proyecciones de usuario

`core/db/selects.ts` define dos *selects* de Prisma reutilizables:

- `publicUserSelect`: id, nombre, apellido, localidad, foto. **Sin** email, teléfono ni domicilio.
  Se usa en listados y perfiles públicos (contratistas, servicios).
- `contactUserSelect`: todo lo de `publicUserSelect` + email, teléfono, domicilio. Se usa **solo**
  entre las dos partes de una solicitud existente (el contacto se habilita cuando hay una relación
  comercial real, no antes).

**Para desarrollos nuevos:** cualquier campo nuevo de usuario que sea sensible (otro dato de
contacto, algo financiero, etc.) tiene que sumarse explícitamente a uno de los dos selects, nunca
al modelo de Prisma sin pasar por acá — si no, se filtra por default en cualquier respuesta que
incluya `users`.

### 2.4 Reglas de roles

`ADMIN`, `PRODUCTOR`, `CONTRATISTA`. Productor y contratista son mutuamente excluyentes (un usuario
es uno o el otro, nunca ambos); ADMIN se suma a cualquiera. Guardas explícitas en
`usuario.service.ts`: no se puede quitar el rol ADMIN al último admin, no se puede borrar al último
admin, no se puede quitar un rol de negocio que tenga datos asociados (campos, servicios). Los
perfiles 1:1 (`productor_profile`, `contratista_profile`) se sincronizan con los roles **dentro de
una transacción** (`usuario.repository.ts`, método `save`), para que nunca quede un rol sin su
perfil o viceversa.

---

## 3. Validación y defensa en profundidad

### 3.1 Las dos capas: Zod (API) y CHECK (base)

- **Zod** (`*.schema.ts` en cada módulo) valida en **runtime** todo lo que entra por la API —
  body, query, params— y de ahí derivan los tipos TypeScript (DTO) que usa el resto del código.
  Rechaza con 400 `VALIDATION_ERROR` y el detalle por campo (`errorMiddleware.ts`).
- **CHECK constraints** en las migraciones de Prisma (`packages/database/prisma/migrations/`)
  protegen la **base** directamente: hectáreas y precios > 0, puntaje entre 1 y 5, fecha de fin ≥
  inicio, coordenadas en rango válido (latitud ±90, longitud ±180), en campo, localidad, precio,
  insumo, solicitud, solicitud_insumo, valoracion y contratista_profile.

Por qué las dos: Zod protege el camino que pasa por la API; el CHECK protege contra cualquier otro
camino que escriba directo en la base (un script, el seed, otra aplicación) — es la definición
exacta de "defensa en profundidad": dos capas independientes cubriendo la misma regla desde
ángulos distintos, para que una falla en una no deje el dato corrupto.

**Para desarrollos nuevos:** toda regla de "este número tiene que ser positivo/este rango es
válido" debería ir en **ambos** lados — Zod para el feedback inmediato al usuario, CHECK para que
la base nunca quede en un estado imposible pase lo que pase.

### 3.2 Nunca confiar en datos de negocio que vengan del cliente

El patrón más repetido y más importante del proyecto: **todo lo que determina plata o identidad
se resuelve del lado del servidor**, nunca del body que manda el cliente.

- El precio de un servicio sale del catálogo vigente (`precio`, el de fecha de inicio más reciente
  que no sea futura), nunca de lo que mande el front.
- El precio de cada insumo sale de `insumo.precio_referencia`, nunca del body de la solicitud.
- El productor sale del JWT (`req.user`), el contratista sale del servicio elegido — ninguno de
  los dos se acepta como parámetro editable.
- `calcularImportes` (función pura, testeada sin HTTP ni base) hace el cálculo final y es la única
  fuente de verdad de cuánto cuesta una solicitud.

Esta regla es la base de por qué AgroApp no tiene el hallazgo #1 de `auditoria.md` ("el comprador
fijaba el precio de los insumos del vendedor") — y es el criterio a aplicar en cualquier feature
nueva que involucre dinero, roles o identidad: si lo decide el cliente, no es confiable.

### 3.3 Validación de archivos subidos (fotos de perfil)

`auth.router.ts` usa `multer` (memoria, límite 5 MB) con un `fileFilter` que restringe el
`Content-Type` declarado a `image/jpeg|jpg|png|webp`. Pero el filtro de `multer` solo mira lo que
el cliente *dice* que es el archivo, no lo que *es* realmente — por eso `auth.service.ts`
(`updateFoto`) **reprocesa igual con `sharp`** (redimensiona a 256×256, reconvierte a WebP): si el
archivo no es una imagen válida de verdad, `sharp` falla al procesarlo y se rechaza con 400, antes
de llegar a subirse a Supabase Storage. Nunca se confía en una extensión ni en un MIME declarado
por el cliente para decidir qué hacer con un archivo.

**Para desarrollos nuevos que acepten subida de archivos:** mismo patrón — validar tipo declarado
como primer filtro rápido, pero **reprocesar con una librería que entienda el formato real** antes
de persistir, nunca confiar solo en la extensión o el `Content-Type` del request.

---

## 4. Middlewares de seguridad transversal (`core/http/expressApp.ts`)

| Middleware | Qué hace | Estado |
|---|---|---|
| `helmet()` | Headers de seguridad (anti-clickjacking, anti MIME-sniffing, etc.) | Activo, pero con `contentSecurityPolicy: false` — ver 5.3 |
| `cors()` | Lista blanca de orígenes que pueden leer la respuesta desde un navegador | Activo, pero con fallback abierto si falta la variable — ver 5.1 |
| `express.json({ limit: '100kb' })` | Tope de tamaño del body, evita abusos con payloads gigantes | OK |
| `morgan` | Logging de requests; formato `combined` en producción, `dev` en el resto | OK |
| `rateLimit` global | 600 req/15 min por IP en producción (desactivado fuera de prod) | OK para un TP; no sirve con más de una instancia (es en memoria) |
| `rateLimit` en `/auth/login` y `/auth/register` | 20 intentos/15 min por IP | OK, protege fuerza bruta de credenciales |

`cors`, importante: es una protección **del navegador**, no de la API — le dice al navegador qué
orígenes pueden *leer* la respuesta vía JavaScript, pero no impide que alguien llame a la API
directo con `curl`. La protección real contra acceso no autorizado es la autenticación (sección 1
y 2), nunca CORS.

---

## 5. Los issues de la cátedra, uno por uno (todos sin implementar al 22/12/2026)

Ninguno bloquea la entrega (`#43`: *"Qué bloquea la entrega: Nada"*), pero son la lista de
hardening a aplicar antes de cualquier uso real más allá del TP.

### 5.1 `#32` — CORS con fallback abierto

`env.ts`: `CORS_ORIGIN` por defecto es `"*"`, y `expressApp.ts` traduce eso a `origin: true`
(refleja cualquier origen) si falta la variable. Falla **abierto**, al revés de cómo el proyecto ya
maneja `JWT_SECRET` (que falla cerrado, ver 1.1). **Fix:** mismo criterio — si `CORS_ORIGIN` no
está en producción, explotar al arrancar en vez de abrir todo.

### 5.2 `#33` — Secreto JWT por defecto en el `docker-compose`

`docker-compose.yml` trae un `JWT_SECRET` de demo aun corriendo con `NODE_ENV: production`. El
guard de `env.ts` solo rechaza el secreto de *desarrollo* (`dev-secret-change-me`), no este otro.
**Fix:** sacar el default del compose, o sumar ese valor a la lista que el guard rechaza.

### 5.3 `#34` — Fuga de ubicación exacta de un campo — ver sección 2.2.

### 5.4 `#35` — Error crudo de Supabase devuelto al cliente

`core/storage/supabaseStorage.ts`: si falla la subida, el `error.message` del SDK de Supabase (un
detalle interno del proveedor) se manda tal cual al cliente, rompiendo el criterio del resto del
proyecto de no filtrar mensajes internos en los 5xx (ver `errorMiddleware.ts`, sección 4). **Fix:**
mensaje genérico al cliente, loguear el detalle solo en el servidor.

### 5.5 `#36` — Cambiar la contraseña no invalida tokens — ver sección 1.3.

### 5.6 `#37` — Swagger público en todos los entornos

`/docs` se monta siempre en `expressApp.ts`, sin condición de entorno ni auth. No es una
vulnerabilidad en sí, pero expone el contrato completo de la API (incluidos endpoints de admin) sin
necesidad funcional en producción. **Fix:** montarlo solo fuera de producción, o protegerlo con
`requireAuth` + rol ADMIN.

### 5.7 `#38` — Token y PII en `localStorage` — ver sección 1.4.

### 5.8 `#39` — Eliminar solicitud sin manejo de error

`apps/web/src/pages/SolicitudDetailPage.tsx`: el borrado (acción de admin) no tiene try/catch; si
falla, no hay feedback visible y queda una promesa rechazada sin capturar. **Fix:** envolver en
try/catch, igual que las otras mutaciones del mismo archivo (`cambiar`, `valorar`).

### 5.9 `#40` — Credenciales del seed hardcodeadas en el test e2e

`apps/web/e2e/flujo.spec.ts` tiene escritas las credenciales de demo (incluida la de admin). Son de
demostración, no reales, pero el riesgo es desplegar con el seed cargado y un admin de contraseña
pública conocida. **Fix:** leerlas de variables de entorno en el test; documentar que esas cuentas
no deben existir en producción.

### 5.10 `#41` — Fallback silencioso a `localhost:3000`

`apps/web/src/api/base.ts`: si falta `VITE_API_URL` al buildear, el front de producción apunta a
`localhost` sin aviso — carga pero todo falla, con diagnóstico confuso. **Fix:** validar al
buildear que la variable esté definida en producción; fallback solo en desarrollo.

### 5.11 `#42` "Road ahead" — temas fuera de alcance del TP, para profundizar después

Rate limiting en memoria (no sirve con más de una instancia); CSP de helmet deshabilitada (ver
4, `contentSecurityPolicy: false`); `err.meta` de Prisma expuesto en los 400 de duplicado/FK
(`errorMiddleware.ts`, filtra el mensaje en los 500 pero no los `details` de P2002/P2003); el patch
global de `BigInt.prototype.toJSON` (pierde precisión arriba de 2^53, poco probable con
autoincrement pero es un comportamiento global que convendría acotar a la serialización); búsqueda
geográfica en memoria (no escala; un índice espacial en SQL resolvería esto con volumen real);
`O(n²)` chico en `valoracionStats`.

---

## 6. Checklist rápido para features nuevas

Antes de dar por terminada una ruta nueva, repasar:

- [ ] ¿Tiene `requireAuth` si no debería ser pública?
- [ ] ¿Tiene `requireRole(...)` si solo ciertos roles pueden usarla?
- [ ] Si recibe un id de un recurso ajeno al usuario (`id_campo`, `id_servicio`, etc.), ¿valida
      que le pertenezca (o que sea admin) antes de usarlo? (sección 2.2)
- [ ] ¿Todo el body/query/params pasa por un schema de Zod?
- [ ] ¿Algún dato sensible nuevo necesita sumarse a `publicUserSelect`/`contactUserSelect`, o
      mantenerse fuera de ambos? (sección 2.3)
- [ ] ¿Algún precio/importe/identidad se podría estar leyendo del body en vez de resolverse en el
      servidor? (sección 3.2)
- [ ] Si valida un rango o una positividad con Zod, ¿conviene también un CHECK en la migración?
      (sección 3.1)
- [ ] Si sube un archivo, ¿se reprocesa con una librería que entienda el formato real, en vez de
      confiar en el tipo declarado? (sección 3.3)
- [ ] ¿El error que puede tirar esta ruta se traduce a un `{ code, message }` controlado, sin
      filtrar detalles internos del proveedor/ORM? (sección 4, `errorMiddleware.ts`)

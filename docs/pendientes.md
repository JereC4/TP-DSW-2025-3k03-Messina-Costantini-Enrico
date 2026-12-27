# Pendientes y próximos pasos

La entrega del trabajo práctico está cerrada. Esto es lo que quedó identificado para seguir mejorando el proyecto.

## Antes de volver a publicar la app

- [ ] Resolver los hallazgos de la revisión de la cátedra, que están en los [issues abiertos](https://github.com/JereC4/TP-DSW-2025-3k03-Messina-Costantini-Enrico/issues).
- [ ] Elegir un proveedor nuevo de MySQL 8 ([deploy.md](deploy.md)): el que se usaba dio de baja su plan gratuito en diciembre de 2026.
- [ ] Cambiar las contraseñas de los usuarios de prueba que crea el seed antes de abrir la app: las que trae el repositorio son públicas.

## Mejoras

- [ ] Cargar coordenadas al resto de las localidades: el seed cubre las 13 de demostración, las que se den de alta después las carga el administrador.
- [ ] Mover el cálculo de distancia a la base (`ST_Distance_Sphere` con índice espacial) si el volumen de contratistas lo justifica.
- [ ] Decidir si los perfiles públicos de contratistas deben requerir sesión.

## Ideas fuera de alcance (documentadas en [modelo.md](modelo.md))

- Notificaciones por email al cambiar el estado de una solicitud.
- Calendario de disponibilidad del contratista y control de superposición.
- Servicios cotizados por hora o por viaje.

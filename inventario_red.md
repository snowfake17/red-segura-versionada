# Inventario de red escolar

## Descripción

Este documento contiene el inventario de los principales dispositivos de una red escolar simulada. Su objetivo es identificar los activos de red, servicios disponibles y elementos importantes para la administración y seguridad de la infraestructura.

## Inventario de dispositivos

| ID | Dispositivo | IP | Tipo | Ubicación | Servicio principal | Estado |
|---|---|---|---|---|---|---|
| 1 | Router principal | 192.168.10.1 | Router | Site principal | Gateway de red | Activo |
| 2 | Switch core | 192.168.10.2 | Switch | Site principal | Conmutación LAN | Activo |
| 3 | Servidor académico | 192.168.10.10 | Servidor | Centro de datos | Web / SSH | Activo |
| 4 | Equipo administrativo | 192.168.10.20 | PC | Dirección | Sistema escolar | Activo |
| 5 | Cámara IP | 192.168.10.30 | IoT | Pasillo | HTTP | Activo |

## Servicios identificados

| Dispositivo | Servicio | Puerto | Descripción |
|---|---|---|---|
| Servidor académico | HTTP | 80 | Plataforma web académica |
| Servidor académico | SSH | 22 | Administración remota |
| Cámara IP | HTTP | 80 | Monitoreo de video |
| Router principal | Administración | 443 | Gestión segura del equipo |

## Segmentación básica de red propuesta

### Red administrativa

- Contiene equipos de dirección y personal autorizado.
- Tiene acceso a servicios críticos.
- Debe contar con controles de seguridad adicionales.

### Red académica

- Incluye equipos de estudiantes y docentes.
- Permite acceso a recursos educativos.
- Tiene restricciones hacia sistemas administrativos.

### Red IoT

- Incluye cámaras IP y dispositivos inteligentes.
- Debe estar separada de servidores y equipos críticos.
- Solo debe permitir servicios necesarios.

### Red de invitados

- Permite acceso a Internet.
- No debe comunicarse con redes internas.

## Observaciones

- El servidor académico tiene habilitado el servicio SSH, por lo que requiere protección adicional.
- La cámara IP utiliza HTTP, lo que puede representar un riesgo si queda expuesta.
- El equipo administrativo pertenece a una zona crítica de la red.
- Mantener un inventario actualizado facilita la gestión y análisis de riesgos.

## Conclusión

El inventario de red permite identificar dispositivos, servicios y ubicaciones dentro de la infraestructura escolar. La documentación mediante Git y GitHub ayuda a mantener un historial de cambios y facilita el trabajo colaborativo.
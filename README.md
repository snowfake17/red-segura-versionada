# Red segura versionada

## Descripción

Este proyecto documenta una red escolar simulada y sus controles básicos de seguridad.

## Objetivo técnico

Registrar cambios en configuraciones, inventarios y recomendaciones de seguridad usando Git y GitHub.

## Alcance

La práctica se realiza con datos simulados. No se utilizan IP públicas reales ni credenciales.

## Flujo de trabajo

1. Crear una rama.
2. Realizar cambios.
3. Crear commits.
4. Subir la rama a GitHub.
5. Crear un pull request.
6. Solicitar revisión.
7. Fusionar cambios aprobados.
Comandos:
git add README.md
git commit -m "Actualizar documentacion general del proyecto"
git push origin docs-generales

actualizar-readme-redes
## Enfoque de redes

El proyecto permite documentar dispositivos, servicios y segmentación básica de una red escolar.
=======
## Enfoque de ciberseguridad

El proyecto permite identificar riesgos, proponer reglas de firewall y documentar incidentes.
main

## Reflexión final

1. ¿Por qué es útil Git en redes y ciberseguridad?

Git permite llevar un historial de cambios en documentos técnicos, configuraciones y reportes de seguridad. Ayuda a saber quién realizó modificaciones y facilita la recuperación de versiones anteriores.

2. ¿Qué ventaja tiene trabajar con ramas?

Las ramas permiten que varios integrantes trabajen al mismo tiempo sin afectar la versión principal del proyecto. También permiten probar cambios antes de integrarlos.

3. ¿Por qué es importante revisar cambios antes de fusionarlos?

La revisión ayuda a detectar errores técnicos, información incorrecta o configuraciones inseguras antes de aplicarlas en la versión principal.

4. ¿Qué pasaría si una configuración de firewall se modifica sin historial?

Sería difícil identificar quién realizó el cambio, cuándo ocurrió y cómo regresar a una configuración segura anterior.

5. ¿Qué información sensible no debe subirse a GitHub?

No deben publicarse contraseñas, claves privadas, credenciales, datos personales, direcciones IP reales de instituciones ni configuraciones de seguridad reales.
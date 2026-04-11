# ProyectoGrado-MonitoreoEnergetico -  Sistema de Monitoreo y Control Energético
Proyecto de Grado: Sistema de monitoreo y control energético para el bloque D, Unidad Central del Valle del Cauca con aplicación móvil.

## Descripción del Proyecto
Este repositorio contiene el código y la documentación para el proyecto de grado enfocado en el desarrollo de un sistema de monitoreo y control energético para bloques universitarios en Colombia, con una aplicación móvil para visualización y gestión de datos en tiempo real.

## Reglas de Colaboración (GitHub Flow)

Nuestro equipo seguirá el flujo de trabajo de "GitHub Flow" para la gestión de ramas y contribuciones. Este flujo se caracteriza por su simplicidad y rapidez para integrar nuevas funcionalidades.

1.  **`main` branch:** Es la rama principal y siempre debe estar en un estado desplegable y funcional. No se realizan cambios directos a esta rama.
2.  **Creación de Ramas de Características (Feature Branches):**
    * Para cada nueva funcionalidad, corrección de bug, o mejora, se creará una nueva rama *siempre* desde `main`.
    * El nombre de la rama debe ser descriptivo (ej. `feat/agregar-dashboard`, `bug/fix-lectura-sensor`, `docs/actualizar-readme`).
3.  **Commits:** Realiza commits pequeños y atómicos que describan claramente los cambios.
4.  **Pull Requests (PRs):**
    * Cuando la funcionalidad esté completa y probada localmente, se abrirá un Pull Request desde la rama de característica hacia `main`.
    * El PR debe incluir una descripción clara de los cambios, su propósito y cualquier instrucción para la revisión.
    * Se requiere al menos **una revisión aprobada** por otro miembro del equipo antes de poder fusionar el PR.
    * Asegúrate de que el código cumpla con el checklist de revisión de código.
5.  **Revisión de Código:**
    * Los revisores deben aplicar el checklist de revisión de código personalizado para asegurar la calidad.
    * Se deben dejar comentarios constructivos y sugerencias.
6.  **Fusión (Merge):**
    * Una vez que el PR haya sido aprobado y todos los checks (si los hay) pasen, se puede fusionar a `main`.
    * Se recomienda utilizar "Squash and Merge" o "Rebase and Merge" para mantener un historial limpio.
7.  **Despliegue:**
    * Cada fusión exitosa a `main` *podría* considerarse un candidato para un despliegue (o una versión de prueba/desarrollo).

Este flujo asegura que `main` siempre esté estable y permite la integración continua de nuevas características.

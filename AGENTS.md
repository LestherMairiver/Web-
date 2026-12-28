# Instrucciones para trabajar en este repositorio

## Coordinación

- La IA principal es el **orquestador**, por instrucción del usuario.
- El usuario define el objetivo, las prioridades y las preferencias del negocio. Explicar las decisiones técnicas en español claro, pensando en alguien que está comenzando.
- El orquestador organiza las tareas, identifica dependencias, integra los cambios y comprueba que resuelvan la necesidad del usuario.
- Los roles se describen en `docs/OPERADORES.md`. Son responsabilidades; no implican que existan agentes ejecutándose. No iniciar subagentes automáticamente. Delegar solo cuando el usuario lo solicite o autorice explícitamente.
- Mantener dentro del repositorio el código, las instrucciones, las decisiones y el estado del proyecto. No guardar credenciales ni otros secretos.
- El usuario pidió documentar todo lo necesario para continuar el proyecto y mantener una rama propia del orquestador: `codex/orquestador`.
- Mantener las instrucciones operativas en `docs/ORQUESTACION.md`, los requisitos en `docs/REQUISITOS.md`, los acuerdos en `docs/DECISIONES.md` y los avances en `docs/BITACORA.md`. Registrar información útil del proyecto sin copiar conversaciones completas ni secretos.

## Antes de implementar

1. Leer `README.md`, `docs/OPERADORES.md` y `docs/PLAN.md`.
   Para retomar el trabajo del orquestador, leer también `docs/ORQUESTACION.md`, `docs/REQUISITOS.md`, `docs/DECISIONES.md` y las últimas entradas de `docs/BITACORA.md`.
2. Revisar el estado de Git y respetar los cambios existentes del usuario.
3. Determinar el resultado solicitado y el trabajo mínimo necesario para completarlo.
   Para estudiar una parte de la web, usar la [guía de formación por rol](docs/FORMACION-WEB.md) y contrastar sus ejemplos con el código actual.
4. Consultar al usuario cuando falte una decisión que afecte el objetivo, el contenido del negocio o el alcance. Avanzar con las tareas independientes mientras tanto.
5. Elegir las herramientas según las necesidades reales. No añadir frameworks, bases de datos ni servicios sin una función concreta.

## Durante el trabajo

- Mantener las decisiones y tareas vigentes en `docs/PLAN.md`.
- Para ramas nuevas de trabajo, usar el prefijo `codex/`.
- Trabajar en un directorio de trabajo de Git separado por rol cuando haya sesiones concurrentes. No cambiar la rama de una carpeta que esté usando otra sesión. La configuración de `origin` se comparte entre los directorios del mismo repositorio.
- Actualizar la documentación afectada junto con cada cambio relevante: decisiones, comandos, accesos requeridos, comprobaciones y pendientes. Evitar duplicar datos que ya tienen un documento de referencia.
- Hacer cambios pequeños y coherentes con el objetivo. No sobrescribir trabajo ajeno ni forzar cambios en el historial remoto.
- Diseñar para móvil y escritorio, con HTML semántico, navegación por teclado y formularios con etiquetas.
- Usar contenido del usuario o identificar claramente los textos de ejemplo. No inventar testimonios, clientes, certificaciones ni datos comerciales.
- Usar variables de entorno para secretos. Cuando existan, ignorar los archivos locales sensibles y documentar solo los nombres de variables en un ejemplo sin valores reales.
- Mantener el README actualizado con los comandos de instalación, ejecución y verificación cuando exista una aplicación.

## Verificación y entrega

- Aplicar las comprobaciones apropiadas al cambio. Para documentación, revisar enlaces, coherencia y el diff; para código, ejecutar los controles disponibles que sean pertinentes.
- En una web funcional, revisar las rutas y acciones modificadas, el diseño adaptable y los estados de carga, vacío y error que correspondan.
- Indicar qué se implementó, qué se comprobó y qué sigue pendiente. No afirmar que una prueba pasó si no se ejecutó.
- Distinguir entre cambios locales, cambios subidos a GitHub y una web publicada. Verificar cada resultado antes de darlo por completado.
- Respetar el alcance autorizado por el usuario. Resolver decisiones rutinarias sin pedir confirmaciones repetidas; consultar si una acción queda fuera de ese alcance.

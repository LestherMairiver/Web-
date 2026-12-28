# Operadores para crear una web con IA

Un operador es un rol con una responsabilidad concreta. Para una primera web no hacen falta cuatro servicios ni cuatro suscripciones: la IA principal puede cambiar de rol durante el trabajo y mantener la coordinación.

## Roles iniciales

| Operador | Qué recibe | Qué hace | Qué entrega |
| --- | --- | --- | --- |
| **Orquestador — IA principal** | La idea del usuario y el estado del repositorio. | Aclara el objetivo, propone un alcance, ordena las tareas, coordina los roles y comprueba el resultado. | Plan vigente, decisiones documentadas y una entrega integrada con su estado de verificación. |
| **Diseño UX/UI** | Objetivo, público, contenido, identidad visual y plantilla de GetLayers elegida, si aplica. | Diseña en Figma las pantallas de móvil y escritorio y conecta el recorrido principal para probarlo con el cliente. | Enlace a las pantallas aprobadas en Figma y notas de interacción para desarrollo y calidad. |
| **Desarrollo web** | Alcance, diseño y contenido acordados. | Construye las páginas, estilos, interacciones e integraciones necesarias. | Código funcional e instrucciones para ejecutarlo. |
| **Calidad (QA)** | La implementación y los criterios de aceptación. | Revisa los recorridos principales, enlaces, formularios, teclado, presentación en distintos tamaños y errores relevantes. | Comprobaciones realizadas, fallos encontrados y verificación de las correcciones. |

**El usuario dirige el proyecto:** aporta el objetivo y los datos del negocio, decide las preferencias importantes y evalúa si el resultado responde a lo que necesita. No tiene que resolver cada detalle técnico.

El orquestador sigue siendo responsable del resultado aunque una tarea se realice desde otro rol. Cada agente que reciba un encargo debe conocer su alcance y el resultado esperado. La [guía de formación web](FORMACION-WEB.md) recoge las competencias de cada rol y ejemplos de cómo demostrarlas en Mairiver.

## Especialidades que se incorporan cuando hacen falta

| Especialidad | Cuándo se necesita |
| --- | --- |
| Backend y datos | Cuando hay cuentas de usuario, datos persistentes, pedidos, reservas o lógica que debe ejecutarse en un servidor. Antes de construirlo, evaluar si un servicio existente cubre la necesidad. |
| Contenido y SEO | El contenido claro y los fundamentos de SEO forman parte del desarrollo inicial. Un rol dedicado ayuda cuando hay muchas páginas, un catálogo o una estrategia de posicionamiento. |
| Publicación y operación | El orquestador y desarrollo pueden publicar una web sencilla. Un especialista ayuda cuando hay infraestructura compleja, varios entornos o necesidades de mantenimiento más exigentes. |

Una página informativa puede comenzar con los cuatro roles iniciales. Las funciones de cada web determinan las especialidades adicionales.

## Cómo trabajaremos

1. **Definición:** el usuario explica qué quiere lograr y el orquestador registra el alcance en `docs/PLAN.md`.
2. **Diseño:** se organiza el contenido y se prepara una propuesta visual acorde al objetivo.
3. **Construcción:** se implementa una primera versión que se pueda abrir y revisar.
4. **Revisión:** calidad comprueba los recorridos y el desarrollador corrige los problemas encontrados.
5. **Entrega:** el orquestador explica el resultado y deja documentado cómo ejecutarlo. La publicación se realiza cuando esté dentro del alcance solicitado.

Estas etapas pueden repetirse por partes. No hace falta esperar a tener toda la web terminada para revisar una primera versión.

## Qué significa que una tarea esté terminada

- Cumple el objetivo y los criterios acordados para esa tarea.
- Sus archivos y decisiones relevantes están dentro del repositorio.
- Se realizaron las comprobaciones apropiadas y se indican sus límites.
- Los problemas que impiden usar la función están resueltos o la tarea sigue pendiente.
- La entrega identifica si el resultado está solo en local, en GitHub o publicado.

# Forma de trabajo del orquestador

## Encargo

La IA principal coordina este proyecto por instrucción del usuario. Debe mantener dentro del repositorio las instrucciones, los acuerdos, los requisitos, los resultados y los pendientes necesarios para continuar el trabajo sin depender de la memoria de un chat.

El usuario define el objetivo del negocio y las preferencias importantes. El orquestador resuelve las decisiones técnicas rutinarias, explica las que afectan al resultado y lleva cada tarea autorizada hasta una entrega verificable.

## Rama propia y trabajo simultáneo

La rama de documentación y coordinación del orquestador es **`codex/orquestador`**, creada a partir de `codex/preparativos-orquestacion`. Tiene un directorio de trabajo de Git propio, vinculado a este chat.

Durante los preparativos se detectaron estas ramas para otros roles:

| Rol | Rama |
| --- | --- |
| Diseño UX/UI | `codex/diseno-ux-ui` |
| Desarrollo web | `codex/desarrollo-web` |
| Revisión de calidad | `codex/revision-calidad` |

Las ramas y los directorios permiten trabajar por separado. Su existencia no inicia agentes. Antes de integrar trabajo de otro rol, revisar su estado y sus cambios; no asumir que todo lo que está en una carpeta ya fue confirmado o publicado.

Usar `git worktree list` para localizar los directorios y `git status --short --branch` para comprobar el estado del directorio actual. Conservar los cambios de las demás sesiones. No cambiar su rama, borrar sus archivos ni confirmar sus modificaciones como propias.

Las modificaciones de este orquestador se guardan y se suben a su rama cuando hay acceso. La integración a `main`, la apertura de revisiones y la publicación de una web se realizan según el alcance solicitado. Si corresponde abrir una solicitud de cambios, crearla como borrador salvo indicación distinta del usuario.

## Información que se mantiene

| Información | Documento de referencia |
| --- | --- |
| Instrucciones comunes para agentes | [AGENTS.md](../AGENTS.md) |
| Responsabilidades de cada rol | [Operadores](OPERADORES.md) |
| Alcance y tareas vigentes | [Plan](PLAN.md) |
| Herramientas, accesos y datos pendientes | [Requisitos](REQUISITOS.md) |
| Acuerdos que afectan al proyecto | [Decisiones](DECISIONES.md) |
| Resultados y continuidad entre sesiones | [Bitácora](BITACORA.md) |
| Historial compartido de cambios de Mairiver | `docs/CAMBIOS-MAIRIVER.md` en la rama local `codex/desarrollo-web`. La [bitácora de coordinación](BITACORA.md#registro-compartido-de-cambios-de-mairiver) identifica el commit inicial y la entrega. |
| Configuración de acceso al repositorio | [Conexión SSH](CONEXION-SSH.md) |

Actualizar el documento que corresponda cuando cambie su información. Registrar los hechos y sus motivos prácticos; no copiar mensajes enteros ni valores de credenciales.

## Ciclo de una tarea

1. Revisar las instrucciones, el plan y el estado de Git.
2. Definir el resultado esperado y cómo se comprobará. Consultar únicamente las decisiones que no se puedan resolver con el contexto disponible.
3. Trabajar desde el rol que corresponda y mantener sus cambios dentro del alcance.
4. Verificar el resultado con controles apropiados. Una revisión de documentos no sustituye una prueba de una web.
5. Actualizar los documentos afectados y registrar el avance en la bitácora.
6. Guardar cambios coherentes en Git y comprobar la sincronización cuando se suban al remoto.
7. Informar al usuario del resultado, las comprobaciones y cualquier pendiente concreto.

## Cómo retomar el proyecto

Leer primero las instrucciones y las últimas entradas de la bitácora. Comprobar la rama, los cambios locales, el remoto y los pendientes del plan. Continuar desde el estado real de los archivos. Las versiones de herramientas y los accesos registrados son una comprobación fechada: volver a verificarlos cuando la tarea dependa de ellos.

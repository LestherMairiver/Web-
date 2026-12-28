# Decisiones del proyecto

Este registro conserva acuerdos vigentes y sus motivos. Si cambia una decisión, registrar el nuevo acuerdo y actualizar los documentos afectados.

| ID | Fecha | Decisión | Motivo |
| --- | --- | --- | --- |
| D01 | 2026-12-16 | Usar `LestherMairiver/Web-` para el proyecto. | Repositorio indicado por el usuario. |
| D02 | 2026-12-16 | La IA principal actúa como orquestador. | Encargo explícito del usuario para organizar el trabajo. |
| D03 | 2026-12-16 | Mantener la documentación necesaria dentro del repositorio. | Permitir continuidad, revisión y acceso desde otras sesiones. |
| D04 | 2026-12-16 | Usar `codex/orquestador` como rama propia de coordinación. | El usuario solicitó una rama propia para documentar el trabajo. |
| D05 | 2026-12-16 | Separar los directorios de trabajo por rol. | Se observaron otras ramas y modificaciones en la carpeta compartida; el aislamiento evita interferir con ellas. |
| D06 | 2026-12-16 | Comenzar con orquestación, UX/UI, desarrollo y calidad. | Cubren una primera web; las especialidades adicionales dependen de sus funciones. |
| D07 | 2026-12-16 | Elegir la tecnología después de definir la primera web. | Todavía no se conocen sus funciones ni el alcance. |
| D08 | 2026-12-16 | Cambiar `origin` de HTTPS a SSH. | El usuario proporcionó `git@github.com:LestherMairiver/Web-.git` y pidió usar esa conexión. |
| D09 | 2026-12-16 | Usar una clave SSH exclusiva de este repositorio. | Permite acceso al repositorio sin cambiar la sesión de GitHub CLI. El usuario confirmó haberla registrado con escritura. |
| D10 | 2026-12-16 | Usar GetLayers como biblioteca de plantillas para los pedidos web. | El usuario la indicó como herramienta de trabajo. Diseño evalúa la plantilla según el objetivo de cada cliente. |
| D11 | 2026-12-16 | Usar Figma para el diseño y los prototipos del agente de UX/UI. | El cliente podrá revisar el recorrido y desarrollo recibirá las pantallas acordadas para implementarlas. |
| D12 | 2026-12-16 | Preparar sitios estáticos de acceso público, sin cuentas de visitantes. | El usuario quiere entregar páginas que se abran directamente en el dominio del cliente. |
| D13 | 2026-12-23 | Aplicar el nombre Mairiver y la paleta acordada a una variante local de Auralis. | El usuario quiere ver la identidad en la maqueta antes de continuar el diseño. Los colores y sus usos se detallan en el [plan](PLAN.md). |

Los detalles cambiantes de herramientas y accesos se mantienen en [Requisitos](REQUISITOS.md); las evidencias y los avances, en la [Bitácora](BITACORA.md).

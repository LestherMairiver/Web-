# Web- · Creación de páginas web con IA

Este repositorio reúne el código, las decisiones y la documentación de nuestras páginas web. El usuario dirige el proyecto y la IA principal actúa como **orquestador**: organiza el trabajo, coordina los roles y verifica cada entrega.

## Por dónde empezar

1. Consulta los [operadores y sus responsabilidades](docs/OPERADORES.md).
2. Define la primera web en el [plan del proyecto](docs/PLAN.md).
3. Sigue las [instrucciones para agentes](AGENTS.md) al trabajar en este repositorio.

## Documentación del orquestador

La rama propia del orquestador es `codex/orquestador`. El repositorio conserva la información necesaria para retomar el trabajo en otra sesión.

| Documento | Contenido |
| --- | --- |
| [Orquestación](docs/ORQUESTACION.md) | Responsabilidades, coordinación de ramas y forma de trabajo. |
| [Formación web del equipo](docs/FORMACION-WEB.md) | Qué debe dominar cada agente y cómo practicarlo en la maqueta de Mairiver. |
| [Del pedido a la entrega](docs/DEL-PEDIDO-A-LA-ENTREGA.md) | Guía para gestionar un encargo web, con un ejemplo de cortinas a medida. |
| [Requisitos](docs/REQUISITOS.md) | Herramientas verificadas, accesos y datos que faltan para crear la primera web. |
| [Decisiones](docs/DECISIONES.md) | Acuerdos del proyecto y sus motivos. |
| [Bitácora](docs/BITACORA.md) | Trabajo realizado, comprobaciones y próximos pasos. |
| [Conexión SSH](docs/CONEXION-SSH.md) | Configuración del repositorio, clave pública y verificación del acceso. |

## Equipo inicial

| Operador | Responsabilidad |
| --- | --- |
| Orquestador | Convertir el objetivo en tareas, coordinar y revisar el resultado. |
| Diseño UX/UI | Organizar el contenido y diseñar una web clara en móvil y escritorio. |
| Desarrollo web | Construir las páginas y las funciones acordadas. |
| Calidad (QA) | Verificar navegación, formularios, accesibilidad y funcionamiento. |

Son responsabilidades de trabajo: una misma IA puede desempeñar varios roles. Esta documentación no crea agentes independientes ni instala herramientas.

## Ver las maquetas

**Auralis** es una demo de un estudio creativo ficticio. En el equipo donde se preparó la entrega, abre `entregas/auralis/index.html` en el navegador con conexión a Internet. El recorrido animado carga sus bibliotecas y recursos gráficos desde las direcciones indicadas en el pedido. El archivo se entrega por separado de este repositorio público.

**Mairiver** es la variante de la misma maqueta con la identidad de la agencia. Para revisarla, abre `entregas/mairiver/index.html` en el equipo de la entrega. Usa azul petróleo como color principal, turquesa en los detalles y coral en los botones. Los textos y el formulario son de demostración.

Para comprobar la entrega, recorre las cuatro escenas, vuelve al inicio y prueba el menú móvil y el formulario de demostración. El [plan del proyecto](docs/PLAN.md) recoge el alcance y los resultados.

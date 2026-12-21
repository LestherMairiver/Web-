# Plan del proyecto

## Objetivo actual

Crear y revisar la demo de Auralis a partir del ZIP y las especificaciones entregadas por el usuario. La IA principal coordina el trabajo como orquestador.

## Decisiones tomadas

| Decisión | Acuerdo |
| --- | --- |
| Lugar de trabajo | Código, documentación, planes y decisiones dentro de este repositorio. |
| Coordinación | La IA principal actúa como orquestador. |
| Tipo de entrega | Sitio web estático y público. El visitante abre el dominio y consulta las páginas sin registrarse ni iniciar sesión. Los archivos listos para publicar se pueden entregar en una carpeta o en un ZIP. |
| Roles iniciales | Orquestador, diseño UX/UI, desarrollo web y calidad. |
| Agentes independientes | No están configurados. Los roles se pueden desempeñar desde la misma IA. |
| Tecnología de Auralis | Un HTML con CSS y JavaScript integrados. Three.js 0.180.0 dibuja las escenas y Lenis 1.3.19 suaviza el desplazamiento. |

## Estado de preparación

- [x] Vincular el repositorio remoto al proyecto local.
- [x] Documentar el rol del orquestador y las responsabilidades del equipo.
- [x] Crear instrucciones para futuros agentes que trabajen en el repositorio.
- [x] Confirmar acceso de escritura por SSH: lectura remota y simulación de subida de `codex/orquestador` completadas. Detalles en [Conexión SSH](CONEXION-SSH.md).
- [x] Definir los cuatro actos, la interacción, los textos y el entregable a partir del pedido de Auralis.
- [x] Preparar el HTML y probarlo en el navegador.

## Primera entrega · Auralis

| Dato | Estado |
| --- | --- |
| Marca y objetivo | Auralis, estudio creativo ficticio. La página presenta sus servicios de diseño, movimiento y experiencias interactivas. |
| Recorrido | Al desplazarse, una X de partículas da paso a la mano, la ola y el árbol. El último acto contiene el formulario de muestra. |
| Contenido | Textos y cifras de ejemplo en inglés del pedido. El formulario valida nombre y correo y confirma su carácter de demostración en el propio navegador. |
| Entrega | Archivo local `entregas/auralis/index.html`. El navegador carga las bibliotecas, las fuentes, los destellos y las nubes de puntos por HTTPS. |
| Distribución | La rama pública recoge la documentación de la adaptación. El HTML derivado de la plantilla se entrega localmente. |
| Publicación | Pendientes el dominio y el alojamiento si se decide publicar. |

### Comprobaciones de la demo

Se recorrieron los cuatro actos en Chrome a 1200 × 640 y con emulación móvil a 390 × 780. En ambos tamaños se cargaron los dos archivos de puntos con respuesta HTTP 200, se dibujaron las escenas WebGL y se completó el formulario de demostración sin errores de JavaScript. Se verificaron el menú móvil, el cierre con Escape, la navegación de vuelta al inicio y la validación de campos obligatorios. Se probó además el recorrido con movimiento reducido y con la descarga de Three.js interrumpida.

## Criterio para terminar la preparación

La preparación estará completa cuando tengamos un objetivo y un alcance inicial claros, acceso de escritura al repositorio y las instrucciones para ejecutar y revisar la primera implementación.

## Preparativos del orquestador

- [x] Crear la rama propia `codex/orquestador` con un directorio de trabajo aislado.
- [x] Vincular ese directorio a este chat.
- [x] Documentar el flujo de trabajo, los requisitos y las decisiones.
- [x] Crear una bitácora para poder retomar el proyecto.
- [x] Configurar `origin` con la URL SSH indicada por el usuario.

Consultar los [requisitos vigentes](REQUISITOS.md) para identificar qué hace falta antes de construir la primera web y la [bitácora](BITACORA.md) para conocer los avances.

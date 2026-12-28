# Plan del proyecto

## Objetivo actual

Estudiar cómo está construida la maqueta de **Mairiver** y preparar a cada rol para trabajar sobre ella. El constructor, UX/UI y calidad revisaron el código y el comportamiento de la web. La [guía de formación](FORMACION-WEB.md) recoge sus hallazgos y ejercicios. La marca se dirige al mercado nicaragüense y ofrece marketing digital, gestión de Google Ads, SEO y desarrollo web.

### Identidad de Mairiver

| Color | Código | Uso acordado |
| --- | --- | --- |
| Azul petróleo | `#123E49` | Color principal. Define el fondo y la atmósfera de las escenas. |
| Turquesa | `#59D7CA` | Color secundario para partículas y detalles gráficos. |
| Coral | `#FF886B` | Botones y llamadas a la acción, con texto azul petróleo. |

El usuario encargó al constructor una primera adaptación de nombre y color. La entrega local de esta variante se guarda en `entregas/mairiver/index.html`. Los textos en inglés y las cifras siguen siendo contenido de muestra de la plantilla.

### Cómo trabajaremos la identidad

| Etapa propuesta | Trabajo y resultado |
| --- | --- |
| Entender el negocio | El usuario describe a su primer cliente ideal, el servicio que le ofrecería y el problema que resolvería. El orquestador lo resume en una frase que el usuario pueda usar para presentar el negocio. |
| Encontrar la voz | A partir de esa frase, elegimos cómo hablarle al cliente. Lo probamos con un titular de portada y el texto de un botón. Si hace falta un nombre, exploramos opciones en esta etapa. |
| Elegir el aspecto | UX/UI propone dos direcciones en Figma sobre la misma portada, con el mismo mensaje. El usuario compara el logotipo, el color, la tipografía y el uso del movimiento en móvil y escritorio. |
| Llevar la identidad a la web | Diseño recoge la opción elegida en una guía breve. El constructor aplica los estilos y textos a la maqueta. Calidad comprueba legibilidad, contraste y navegación. |

La primera conversación parte de un encargo concreto que al usuario le gustaría recibir. Las cifras, los servicios y los textos de muestra de Auralis pertenecen a la demo.

## Decisiones tomadas

| Decisión | Acuerdo |
| --- | --- |
| Lugar de trabajo | Código, documentación, planes y decisiones dentro de este repositorio. |
| Coordinación | La IA principal actúa como orquestador. |
| Tipo de entrega | Sitio web estático y público. El visitante abre el dominio y consulta las páginas sin registrarse ni iniciar sesión. Los archivos listos para publicar se pueden entregar en una carpeta o en un ZIP. |
| Roles iniciales | Orquestador, diseño UX/UI, desarrollo web y calidad. |
| Delegación | El orquestador asigna trabajo a un agente cuando el usuario lo solicita. El constructor recibió el encargo de aplicar la identidad de Mairiver. |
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

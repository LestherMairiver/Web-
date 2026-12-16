# Del pedido a la entrega de una web

Esta guía usa un pedido ficticio de cortinas a medida. El caso supone que el negocio necesita ver las medidas y el tipo de tela antes de dar un precio. Por eso, la primera versión presenta los productos y permite pedir una cotización por WhatsApp. Si el negocio vende cortinas con precios fijos y quiere cobrar en línea, la propuesta deberá incluir decisiones sobre variantes, existencias, pagos, envíos y pruebas de compra.

Tú llevas la relación con el cliente y acuerdas el precio y las fechas. El orquestador convierte los acuerdos en tareas para diseño, desarrollo y calidad, reúne sus resultados y te da una versión para presentar. El cliente valida la información de su negocio y decide cuándo está listo para publicar.

## 1. Recibir y entender el pedido

Ante «quiero una página para mi negocio de cortinas», empieza por preguntar **cómo se completó su última venta**. Deja que te cuente qué preguntó la persona, cómo eligió la tela, quién tomó las medidas y en qué momento recibió el precio. Así sabrás qué parte del proceso puede facilitar la web.

| Pregunta al cliente | Decisión que permite tomar |
| --- | --- |
| ¿Qué debería poder hacer una persona al entrar? | Elegir entre pedir cotización, agendar una visita o comprar. |
| ¿Qué tipos de cortinas vende y a quién? ¿Qué le preguntan antes de elegir? | Elegir las categorías y la información que tendrá cada ficha. |
| ¿En qué zonas miden e instalan? ¿Cómo se calcula el precio? | Explicar la cobertura y qué necesita el negocio para cotizar. |
| ¿Por qué canal entran las consultas y quién las responde? | Definir el destino de la acción principal y quién podrá probarla. |
| ¿Tienen fotos, logo, dominio o una web anterior? ¿Quién aprueba? ¿Hay presupuesto o una fecha importante? | Identificar materiales, accesos, límites y disponibilidad del cliente. |

**Entrega de esta etapa.** Tú compartes las respuestas con el orquestador. Recibes una ficha breve con objetivo, público, recorrido principal, persona que decide y preguntas abiertas. Se la devuelves al cliente para confirmar que entendiste el pedido. El repositorio es público, así que los datos personales, condiciones comerciales privadas y accesos se intercambian por un canal privado. En Git puede quedar un resumen de trabajo apto para compartir.

## 2. Acordar el alcance y presentar la propuesta

Con la ficha, el orquestador prepara una lista que tú puedas presupuestar. Una propuesta de ejemplo incluiría una portada, un catálogo con hasta seis modelos, una ficha reutilizable por modelo, una galería de instalaciones y un botón para cotizar. Especifica quién aporta textos y fotos, cuántas revisiones se contemplan, los hitos, precio, forma de pago, dominio, alojamiento, renovaciones y soporte. Fija fechas considerando cuándo llegarán los materiales y quién dará la aprobación.

Escribe al menos una condición que cualquiera pueda probar. Por ejemplo, «desde el móvil, al elegir la cortina blackout y pulsar “Cotizar este modelo”, se abre el chat del negocio con el modelo correcto en el mensaje». Una calculadora automática, un carrito o una agenda pueden presupuestarse por separado si el cliente los pide.

**Se puede iniciar el encargo cuando** tú y el cliente comparten una versión aceptada de la propuesta. Una petición posterior se contrasta con esa versión. Si se trata de una función nueva, explicas su efecto en coste y fecha, y el cliente decide si la incluye ahora o la deja para otra entrega.

## 3. Reunir materiales y organizar el trabajo

Pide solo lo necesario para la versión acordada. Para cada cortina, reúne nombre comercial, foto autorizada, descripción del negocio, opciones disponibles y detalles que el vendedor pueda respaldar. Solicita el logo, la zona atendida y el número comercial que recibirá los mensajes. Para una galería en casas de clientes, confirma cuáles de las fotos pueden publicarse. Si faltan imágenes, diseño puede usar ejemplos identificados en el boceto mientras el cliente selecciona las definitivas.

El orquestador abre el plan de trabajo y asigna entregas concretas. Diseño recibe la ficha y el inventario de materiales. Desarrollo puede preparar el entorno y el enlace de vista previa. Calidad convierte los criterios acordados en recorridos que probará más adelante. Cada tarea tiene un responsable, un resultado esperado y una dependencia cuando corresponda.

**Se puede avanzar por partes.** Una foto pendiente de la galería afecta a esa sección. El equipo aún puede diseñar el catálogo o probar el recorrido de cotización con un modelo de ejemplo.

## 4. Diseñar el recorrido y la apariencia

Con el objetivo del cliente definido, diseño puede partir de una plantilla de GetLayers. Si el cliente ya tiene una favorita, se revisa esa primero. Para el negocio de cortinas interesan una galería donde se aprecien las telas y una ficha desde la que sea fácil pedir medidas o cotización en el móvil. En el plan del pedido se anota el enlace a la plantilla elegida, qué secciones se aprovecharán y qué habrá que adaptar. [Catálogo de GetLayers](https://www.getlayers.ai/templates)

Desarrollo puede usar el prompt disponible para generar una primera versión y adaptarla con las fotos, los textos y el contacto del negocio. La descarga directa del código fuente depende del plan. En este repositorio público documentamos la referencia y las adaptaciones propias. [Documentación de GetLayers](https://www.getlayers.ai/docs) · [Condiciones de uso](https://www.getlayers.ai/terms-of-use)

En Figma, diseño usa la plantilla elegida como referencia y adapta la portada, el catálogo y una ficha con las fotos y los textos del negocio. Prepara vistas para móvil y computadora. En el prototipo conecta las pantallas hasta «Cotizar este modelo» y anota qué modelo debe aparecer en el mensaje al abrir WhatsApp.

Tú compartes el prototipo de Figma con el cliente y le pides «encuentra una cortina para tu dormitorio y muéstrame cómo pedirías el precio». Sus comentarios quedan junto a la pantalla correspondiente. Diseño incorpora los cambios acordados y entrega a desarrollo y calidad el enlace a las pantallas aprobadas, los recursos y las notas sobre los botones. En el plan del pedido se identifica la versión aprobada para que ambos equipos revisen el mismo diseño.

## 5. Construir la versión que se puede probar

Desarrollo empieza por un recorrido completo con un modelo. El orquestador abre la vista previa desde la portada, elige ese modelo y comprueba el destino del botón. Detectar aquí un número equivocado permite corregir la ficha común antes de cargar todo el catálogo.

Después desarrollo incorpora los demás modelos, la galería y el contenido aprobado. Ajusta navegación móvil, tamaño de fotos, textos alternativos y títulos de página. Si hay formulario en el alcance, implementa los campos acordados, los mensajes de error y la confirmación. Entrega un enlace de prueba, la versión que contiene los cambios y las instrucciones para ejecutarla.

## 6. Comprobar la web y corregir errores

Calidad prueba la versión que desarrollo entregó. Un registro útil incluye dispositivo o navegador, pasos, resultado esperado, resultado observado y versión comprobada.

| Prueba | Resultado esperado |
| --- | --- |
| Entrar desde el móvil y elegir un modelo | Se puede leer su ficha, ver su fotografía y llegar al botón de cotización. |
| Abrir WhatsApp desde dos modelos distintos | Los dos botones abren el chat comercial acordado y cada mensaje lleva el nombre del modelo elegido. |
| Realizar un envío de prueba acordado con el cliente | El usuario pulsa enviar desde WhatsApp y el negocio confirma la recepción del mensaje marcado como prueba. |
| Recorrer el catálogo en computadora y con teclado | Los enlaces funcionan y se puede ver qué control tiene el foco. |
| Contrastar el catálogo con la ficha del negocio | Fotos, nombres, cobertura y opciones corresponden a lo que el cliente ofrece. |

Si el botón de blackout abre el chat con «roller», calidad registra el fallo con sus pasos y desarrollo lo corrige. Calidad repite ese recorrido en la versión corregida y comprueba otro modelo. El orquestador reúne el resultado y señala cualquier pendiente que afecte a la entrega.

## 7. Presentar la vista previa y cerrar los cambios

Tú envías al cliente el enlace de la versión revisada y le pides que compruebe el sitio como comprador y como negocio. Por ejemplo, que busque un modelo desde su teléfono y confirme en su WhatsApp comercial la consulta de prueba. También valida las fotos, los nombres y cómo se describe el servicio de instalación.

Consolida sus observaciones en una lista y marca las correcciones incluidas y las nuevas solicitudes. Desarrollo resuelve lo acordado y calidad comprueba los recorridos afectados. Guarda la referencia de la versión aceptada y la fecha de publicación que el cliente aprueba.

## 8. Publicar en el dominio final

Desarrollo publica la versión aceptada en el alojamiento acordado y conecta el dominio. Si ya hay una web en uso, antes del cambio se identifica la versión anterior y la forma de restaurarla. El cliente conserva la titularidad y los accesos que se hayan acordado para dominio y alojamiento.

### Cómo publicar el ZIP de un sitio estático

Abre el ZIP y localiza la carpeta que contiene `index.html`, los estilos y las imágenes. Esa carpeta es la que debe servir el alojamiento. Si hay otra carpeta por encima, usa la carpeta interior.

**Si el cliente empieza sin dominio**, pregunta primero si ya tiene alojamiento web. Si también necesita alojamiento, elijan uno para sitios estáticos. Pueden subir allí la carpeta del ZIP y revisar la web con una dirección provisional mientras eligen el nombre definitivo.

Pide al cliente el nombre comercial tal como quiere que aparezca y dos opciones para la dirección. Comprueba si están disponibles y preséntale el coste del registro, la renovación y, si corresponde, el alojamiento. Una vez elegido el nombre y aceptado el coste, el cliente registra el dominio a su nombre con un correo que controle. Con el dominio registrado, sigue el camino de publicación que corresponda a su alojamiento.

**Si el cliente ya tiene alojamiento con cPanel**, abre **Domains**, busca su dominio y pulsa la ruta de **Document Root** para abrir la carpeta pública correcta. Si el dominio principal usa `public_html`, la portada debe quedar en `public_html/index.html`. Haz una copia de la web anterior si existe. En el administrador de archivos, sube el ZIP con **Upload**, selecciónalo y pulsa **Extract**. Conserva el ZIP de entrega fuera de la carpeta pública una vez extraído. Si el dominio ya apunta a ese alojamiento, abre la dirección para comprobar el resultado. Si está recién registrado, añade el dominio al alojamiento y configura en el proveedor DNS los registros web que indique ese alojamiento. [Dominios en cPanel](https://docs.cpanel.net/cpanel/domains/domains/138/) · [Administrador de archivos](https://docs.cpanel.net/cpanel/files/file-manager/110/)

**Si el cliente solo tiene el dominio**, Netlify Drop es una opción para alojar el sitio. Los nombres de los menús siguientes corresponden a Netlify.

1. Entra en el espacio de Netlify donde el cliente administrará la web. Descomprime el ZIP y arrastra la carpeta que contiene `index.html` a [Netlify Drop](https://app.netlify.com/drop). Abre la dirección provisional que termina en `netlify.app` y revisa portada, fotos y contacto. [Guía de publicación](https://docs.netlify.com/start/quickstarts/netlify-drop-quickstart/)
2. En el proyecto abre **Domain management → Production domains → Add a domain → Add a domain you already own**. Escribe el dominio del cliente. [Asignar un dominio](https://docs.netlify.com/manage/domains/manage-domains/assign-a-domain-to-your-site-app/)
3. Pulsa **Pending DNS verification** junto al dominio. En otra pestaña abre **DNS** en el proveedor que administra esos registros. Copia allí el tipo, nombre y valor que indica Netlify para el dominio raíz y para `www`. Guarda primero los valores anteriores si vas a reemplazar una web y conserva los registros del correo. [Configurar DNS externo](https://docs.netlify.com/manage/domains/configure-domains/configure-external-dns/)
4. Comprueba que el dominio figure como verificado y que **Domain management → HTTPS** muestre el certificado activo. Para la entrega, comprueba que la visibilidad sea pública y abre el dominio con y sin `www` en una ventana privada. [Comprobar HTTPS](https://docs.netlify.com/manage/domains/troubleshooting-tips/)

El orquestador y calidad abren la dirección pública y repiten las pruebas principales desde allí. Comprueban conexión HTTPS, portada, fichas, imágenes y cotización. Si el destino de contacto falla en producción, se corrige o se restaura la versión anterior según el caso. La entrega se registra con la URL definitiva y la versión efectivamente publicada.

## 9. Entregar al cliente y acordar el seguimiento

Prepara un paquete con la dirección pública, el código o acceso al repositorio según lo contratado, una guía corta de operación y los datos de soporte. Indica quién controla dominio y alojamiento, quién paga sus renovaciones, cómo solicitar cambios y qué cubre el mantenimiento acordado. Los accesos se entregan por un canal privado.

En la entrega, haz una demostración breve. El cliente abre la web en su teléfono, elige una cortina y comprueba cómo atender la consulta. Si contrató un sitio que puede editar, pídele que cambie una foto con la guía. Si el mantenimiento queda en tus manos, muéstrale cómo enviarte una foto nueva y el nombre del modelo correspondiente. Registra la recepción, los pendientes con responsable y fecha y, si corresponde, el cierre del pago. Para el seguimiento posterior acuerden quién revisará si llegan las consultas, cuándo y cómo comunicar incidencias.

## Cómo dar seguimiento sin perder el orden

Mantén una fila por entrega en el plan y usa estados que expliquen qué tiene que ocurrir. El responsable actual puede ser el cliente cuando falta material o una decisión suya. Estas tres filas representan un momento hipotético del pedido.

| Entrega | Estado | Responsable actual | Próxima acción | Evidencia para cerrarla |
| --- | --- | --- | --- | --- |
| Ficha de blackout | En revisión | Cliente | Confirmar texto y fotografía en la fecha acordada | Ficha identificada como aprobada. |
| Enlace de cotización | En desarrollo | Desarrollo | Probar dos modelos con la ficha común | Vista previa con ambos enlaces y el destino correcto. |
| Consulta desde el dominio final | Pendiente de publicación | Calidad y cliente | Hacer el envío acordado tras publicar | Confirmación de recepción y URL probada. |

Cuando cambie una etapa o surja un bloqueo, informa al cliente en lenguaje de negocio. Por ejemplo, «Ya puedes revisar el catálogo desde tu teléfono. Nos faltan las fotos de dos modelos. Si las recibimos el jueves, podemos incluirlos en la revisión del viernes. Mientras tanto, estamos probando el botón de cotización».

Para iniciar un pedido real basta con compartir aquí el mensaje del cliente y lo que ya conoces del negocio. La primera entrega del orquestador es la ficha del encargo con las preguntas pendientes. A partir de ella podrás enviar una propuesta con un alcance comprobable.

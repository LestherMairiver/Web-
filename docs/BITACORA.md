# Bitácora del proyecto

Registrar cada avance relevante con su resultado, comprobaciones y pendientes. Git conserva el detalle de los archivos y los commits.

## 2026-12-16 · Preparación inicial

- Se vinculó la carpeta del proyecto con `LestherMairiver/Web-` y se descargó su rama `main`.
- Se documentaron los roles, las instrucciones para agentes y el plan inicial en el commit `ac13424`, desde `codex/preparativos-orquestacion`.
- La cuenta de GitHub CLI `LestherMai` tenía acceso de lectura, por lo que esa conexión no habilitaba subir los preparativos.

## 2026-12-16 · Rama propia y continuidad

- El usuario pidió conservar dentro del repositorio todo lo necesario para trabajar y hacerlo desde una rama propia.
- Se creó `codex/orquestador` a partir de los preparativos, en un directorio de trabajo separado y vinculado a este chat.
- Se observaron ramas para diseño, desarrollo y calidad. Los cambios sin confirmar de la carpeta compartida se dejaron intactos.
- Se añadieron las guías de orquestación, requisitos, decisiones y conexión SSH, con enlaces desde el README y reglas de mantenimiento en `AGENTS.md`.
- Comprobaciones del entorno: Git `2.54.0.windows.1`, GitHub CLI `2.93.0`, Node.js `v24.22.3`; npm no disponible en el PATH de esta sesión.
- Revisión documental completada: 24 enlaces locales válidos y `git diff --cached --check` sin errores. No corresponde ejecutar pruebas de una aplicación porque todavía no existe una implementación.

## 2026-12-16 · Acceso SSH

- El usuario proporcionó la URL SSH y se configuró `origin` para usarla.
- El equipo no tenía un directorio SSH ni una identidad configurada. Se generó una clave exclusiva fuera del repositorio.
- Se configuró la clave pública de servidor de GitHub usando su documentación oficial. La clave privada del equipo permanece fuera de Git.
- Se abrió el formulario de claves del repositorio y el usuario confirmó que registró la clave pública con permiso de escritura.
- Verificación completada: `git ls-remote --symref origin HEAD` devolvió `main` y el commit remoto `76800bea0a747a8927d34e31cf2b35f2e9f65056`.
- Verificación completada: `git push --dry-run origin codex/orquestador` aceptó la creación de la rama remota. Esa simulación verificó el permiso de escritura sin subir cambios.

## 2026-12-16 · Documentación subida a GitHub

- Se subió el commit `32af489f91a67ea13429cfcddbeb0302025d838b` a `origin/codex/orquestador` mediante SSH.
- Se comprobó que el commit local coincidía con el devuelto por `git ls-remote --heads origin refs/heads/codex/orquestador`.
- La rama quedó vinculada a su rama remota y el directorio del orquestador quedó sin cambios pendientes.
- El acceso de escritura está operativo. La primera web sigue pendiente de definición.

## 2026-12-16 · Identidad de Git para el proyecto

Los primeros commits de documentación heredaron el autor global del equipo. Para los siguientes se configuraron en este repositorio el nombre `LestherMairiver` y el correo `noreply` del commit inicial. Se comprobó el autor y el responsable del commit en los cuatro directorios de trabajo. Al retomar el proyecto desde otro equipo, `git var GIT_AUTHOR_IDENT` permite revisar la atribución antes de guardar cambios.

## Pendientes al continuar

Se añadió la [guía del pedido a la entrega](DEL-PEDIDO-A-LA-ENTREGA.md) como referencia para futuros encargos. El caso de cortinas es un ejemplo de planificación.

- Se preparó Auralis como primera demo ejecutable. El pedido especifica una X, una mano, una ola y un árbol animados en una sola página. El HTML se entrega localmente y los resultados de las pruebas están en el [plan](PLAN.md).
- Para una futura publicación se deberá acordar el alojamiento y el dominio.
- El usuario retomó la identidad de su marca tras revisar la maqueta. Se registró el proceso propuesto en el [plan](PLAN.md). El primer dato pendiente es qué cliente quiere atender y qué encargo le gustaría recibir.

## Estudio técnico de Mairiver

El constructor estudió cómo se combinan los colores de CSS y Three.js. Diseño probó el cambio entre el menú móvil y el de escritorio. Calidad bloqueó la descarga de Three.js y probó el contacto en la versión estática. El orquestador repitió la revisión con JavaScript desactivado y comprobó que el contacto queda inaccesible. Los resultados y ejercicios están en la [guía de formación web](FORMACION-WEB.md).

## Registro compartido de cambios de Mairiver

Por acuerdo del usuario, orquestación, UX/UI, desarrollo y calidad consultan `docs/CAMBIOS-MAIRIVER.md` en `codex/desarrollo-web` antes de retomar la web. Desarrollo abrió el registro en el commit local `17fd916`. Quien realiza un cambio guarda el trabajo en Git o en la entrega local identificada y registra antes de cerrar qué cambió, el motivo, la ruta, el commit o respaldo, las comprobaciones y los pendientes.

El Inicio animado de desarrollo está en `entregas/mairiver/index.html` dentro del directorio de trabajo del constructor. El respaldo `entregas/mairiver/archivo-local/index-8230b5b.html` coincide con esa portada según su suma SHA-256. El registro de desarrollo recoge el estado del sitio, sus pruebas y los pendientes, incluido el destino real del formulario.

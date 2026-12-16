# Requisitos para trabajar

Comprobación inicial: **16 de diciembre de 2026**. Actualizar este documento cuando cambien las herramientas, los accesos o las necesidades del proyecto.

## Entorno observado

| Herramienta | Resultado | Uso |
| --- | --- | --- |
| Git | `2.54.0.windows.1` | Historial, ramas y sincronización del repositorio. |
| GitHub CLI | `2.93.0` | Consultas a GitHub. La sesión actual usa `LestherMai` y tiene lectura sobre este repositorio mediante su token. |
| SSH | OpenSSH de Windows disponible | Conexión Git solicitada por el usuario. Clave exclusiva configurada y acceso de escritura verificado mediante una simulación de subida. |
| Node.js | `v24.22.3` disponible desde el runtime de Codex | Puede ejecutar JavaScript en esta sesión. La instalación y versión para el proyecto se decidirán con la tecnología elegida. |
| npm | No se encontró `npm`, `npm.cmd` ni `npm.ps1` en el PATH de esta sesión | Si elegimos herramientas que lo requieren, preparar un gestor de paquetes antes de instalar dependencias. |

Todavía no hay una aplicación ni un `package.json`. No hay comandos de desarrollo, construcción o pruebas del proyecto definidos. No se instalaron frameworks, paquetes ni servicios durante estos preparativos.

## Acceso al repositorio

- Repositorio: `LestherMairiver/Web-`.
- Remoto `origin`: `git@github.com:LestherMairiver/Web-.git`.
- Rama de este orquestador: `codex/orquestador`.
- Configuración y comprobaciones: [Conexión SSH](CONEXION-SSH.md).

Git por SSH y GitHub CLI usan credenciales separadas. El permiso de lectura del token de `gh` no impide subir con la clave SSH autorizada. Si una futura tarea requiere crear una solicitud de cambios o administrar opciones del repositorio mediante la API, verificar ese acceso por separado.

## Lo que necesitamos para empezar la primera web

| Información | Para qué sirve | Estado |
| --- | --- | --- |
| Nombre del negocio, marca o tema | Definir la identidad y el contenido. | Pendiente. |
| Objetivo principal y público | Decidir qué debe facilitar la web a sus visitantes. | Pendiente. |
| Secciones y funciones iniciales | Delimitar una primera entrega útil. | Pendiente. |
| Textos, imágenes, logotipo y referencias disponibles | Preparar el diseño con información real. | Pendiente; se puede avanzar con ejemplos identificados. |

El orquestador puede proponer las secciones, el alcance y la tecnología a partir de una descripción breve del usuario. No hace falta que el usuario elija por su cuenta un framework o una arquitectura.

## Requisitos que dependen de las funciones

| Necesidad | Se resuelve cuando… |
| --- | --- |
| Gestor de paquetes y comandos reproducibles | Se elige una tecnología que los requiera. Registrar la versión y conservar su archivo de bloqueo. |
| Base de datos, cuentas o backend | El alcance incluye persistencia, usuarios u operaciones de servidor. |
| Envío de formularios, correo u otras integraciones | Se define una función que necesite un proveedor externo. |
| Dominio y alojamiento | Se prepara la publicación. Registrar el destino y cómo desplegar. |
| Variables de entorno | Una integración necesita configuración. Documentar nombres y propósito; mantener sus valores sensibles fuera de Git. |

Una página informativa sencilla puede requerir menos herramientas. Añadir cada dependencia por una necesidad concreta.

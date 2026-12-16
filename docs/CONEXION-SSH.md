# Conexión del repositorio por SSH

## Configuración

El usuario solicitó esta URL para `origin`:

```text
git@github.com:LestherMairiver/Web-.git
```

Se usa para descargar y subir cambios. `origin` y la opción local `core.sshCommand` se comparten entre los directorios de trabajo del mismo repositorio.

La identidad de este equipo se guarda en `~/.ssh/id_ed25519_web_codex`, fuera del repositorio. Su parte pública está en `~/.ssh/id_ed25519_web_codex.pub`. `core.sshCommand` selecciona esa identidad y usa `IdentitiesOnly=yes` para este repositorio. Otro equipo necesita su propia configuración y clave.

La clave de servidor de `github.com` se añadió a `known_hosts` a partir de las [claves públicas oficiales de GitHub](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/githubs-ssh-key-fingerprints). No se desactivó la comprobación del servidor.

## Clave pública de este equipo

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFMHpnQj4BGO7h/gxPxOWONP5DMIDgDMzfeljQucRH+Y Codex Web- orquestador
```

Huella de esta clave pública:

```text
SHA256:DHpObyGuszhzDGDJILp0i/8CE0IyC/nOoAD7KjX/+bE
```

Esta es la parte pública que se registra en GitHub. La clave privada no se incluye en los documentos, los commits ni los mensajes.

## Registro en GitHub

El usuario confirmó haber añadido esta clave con permiso de escritura. Para revisar su registro, entrar como propietario en [Deploy keys de Web-](https://github.com/LestherMairiver/Web-/settings/keys).

El procedimiento utilizado fue: **Add deploy key**, título `Codex Web-`, pegar la clave pública, marcar **Allow write access** y guardar con **Add key**. GitHub documenta este procedimiento en su [guía de deploy keys](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys).

## Comprobaciones

Lectura remota y permiso de escritura verificados el **16 de diciembre de 2026**. La comprobación de escritura inicial fue una simulación; el estado de las subidas se registra en la [Bitácora](BITACORA.md).

Desde el directorio de trabajo del orquestador:

```powershell
git remote -v
git config --local --get core.sshCommand
git ls-remote --symref origin HEAD
git push --dry-run origin codex/orquestador
```

Para subir la rama y comprobar su commit remoto:

```powershell
git push --set-upstream origin codex/orquestador
git rev-parse HEAD
git ls-remote --heads origin codex/orquestador
```

Las dos últimas salidas deben indicar el mismo commit. Una subida a GitHub no publica una página web.

GitHub CLI conserva su propia sesión de acceso mediante token. Cambiar la conexión Git a SSH no cambia automáticamente la cuenta ni los permisos utilizados por `gh`.

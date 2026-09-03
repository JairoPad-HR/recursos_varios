# Manual de Usuario: Enlace de GitHub a Servidor Debian 12 (sin GUI) para Despliegue Manual vía `git pull`

## Objetivo

Configurar el acceso SSH entre un servidor Debian 12 headless y GitHub, para poder ejecutar `git pull` manualmente sobre carpetas de proyectos que ya están en producción, sin ninguna automatización (sin cron, sin webhooks, sin scripts de arranque).

## Requisitos previos

- Acceso por terminal (SSH) al servidor Debian 12.
- `git` instalado (`sudo apt install git` si no lo está).
- Una cuenta de GitHub con acceso a los repositorios que se van a enlazar.
- Permisos de administrador o del usuario dueño de las carpetas de producción.

---

## Paso 1: Generar una clave SSH en el servidor

Ejecutar en el servidor:

```bash
ssh-keygen -t ed25519 -C "servidor-produccion-$(hostname)" -f ~/.ssh/github_deploy
```

- Al pedir passphrase, se puede dejar en blanco (recomendado para automatización manual sin fricción) o definir una si se desea mayor seguridad.
- Esto genera dos archivos:
  - `~/.ssh/github_deploy` (clave privada, nunca se comparte)
  - `~/.ssh/github_deploy.pub` (clave pública, esta sí se registra en GitHub)

Ver el contenido de la clave pública para copiarla:

```bash
cat ~/.ssh/github_deploy.pub
```

---

## Paso 2: Registrar la clave en GitHub

Existen dos formas, según cuántos proyectos se vayan a enlazar.

### Opción A — Deploy Key por repositorio (recomendado, más seguro)

1. Entrar al repositorio en GitHub.
2. Ir a **Settings → Deploy keys → Add deploy key**.
3. Pegar el contenido de `github_deploy.pub`.
4. Dejar marcada la opción **de solo lectura** (no otorgar permisos de escritura, ya que solo se hará `pull`).

> **Importante:** una misma clave pública no puede reutilizarse como deploy key en más de un repositorio. Si hay varios proyectos, generar una clave SSH distinta por cada uno:
>
> ```bash
> ssh-keygen -t ed25519 -C "deploy-proyecto2" -f ~/.ssh/github_deploy_proyecto2
> ```

### Opción B — Clave a nivel de cuenta (más simple con muchos proyectos)

1. Entrar a la configuración de la cuenta de GitHub (no del repositorio).
2. Ir a **Settings → SSH and GPG keys → New SSH key**.
3. Pegar el contenido de `github_deploy.pub`.

Con esta opción, una sola clave da acceso de lectura a todos los repositorios de la cuenta.

---

## Paso 3: Configurar SSH para que use la clave correcta

Editar (o crear) el archivo de configuración SSH:

```bash
nano ~/.ssh/config
```

**Caso simple (una sola clave para todo):**

```
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_deploy
    IdentitiesOnly yes
```

**Caso con varias claves (una por proyecto):**

```
Host github-proyecto1
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_deploy_proyecto1
    IdentitiesOnly yes

Host github-proyecto2
    HostName github.com
    User git
    IdentityFile ~/.ssh/github_deploy_proyecto2
    IdentitiesOnly yes
```

> Cuando se usan alias como `github-proyecto1`, el remote de ese repo debe apuntar a `git@github-proyecto1:usuario/proyecto1.git` en lugar de `git@github.com:...`.

Ajustar permisos de los archivos (obligatorio, SSH rechaza claves con permisos abiertos):

```bash
chmod 600 ~/.ssh/github_deploy ~/.ssh/config
```

Probar que la conexión funciona:

```bash
ssh -T git@github.com
```

Debe responder con un mensaje de autenticación exitosa mencionando el usuario de GitHub.

---

## Paso 4: Vincular el `.git` a una carpeta de producción ya existente

Suponiendo que el sistema productivo ya está corriendo en `/var/www/miapp` y solo falta enlazarlo con su repositorio:

```bash
cd /var/www/miapp
git init
git remote add origin git@github.com:usuario/proyecto1.git
git fetch origin
```

### Antes de hacer checkout: revisar archivos locales

```bash
git status
```

Si existen archivos en la carpeta que **no** pertenecen al repositorio (uploads, configuraciones locales, logs, `.env`, etc.), agregarlos a un `.gitignore` **antes** de continuar, para evitar que se marquen como conflicto o se sobrescriban:

```bash
nano .gitignore
```

### Aplicar el contenido del repositorio

```bash
git checkout -f main
```

(Usar `master` en vez de `main` si esa es la rama por defecto del repositorio.)

> ⚠️ **Advertencia:** `checkout -f` sobrescribe archivos locales que coincidan con nombres del repositorio. Verificar primero con `git status` y el `.gitignore`.

### Alternativa más segura (recomendada si hay dudas)

Clonar en una carpeta temporal y comparar antes de tocar producción:

```bash
git clone git@github.com:usuario/proyecto1.git /tmp/proyecto1-check
diff -rq /tmp/proyecto1-check /var/www/miapp
```

Revisar las diferencias reportadas antes de decidir cómo integrar los archivos.

---

## Paso 5: Repetir para cada proyecto adicional

Repetir el **Paso 4** en cada carpeta de producción, cada una con su propio `.git` apuntando a su repositorio correspondiente. No es necesario repetir el Paso 1 si se usó la Opción B (clave a nivel de cuenta); si se usó la Opción A, generar y registrar una clave por proyecto.

---

## Paso 6: Uso diario — actualizar manualmente

Cada vez que se quiera actualizar un proyecto en producción:

```bash
cd /var/www/miapp
git status          # confirmar que no hay cambios locales sin commitear
git pull origin main
```

No existe ningún proceso automático: la actualización solo ocurre cuando se ejecuta este comando manualmente.

### Atajo opcional

Para no escribir la ruta cada vez, se puede definir un alias en `~/.bashrc`:

```bash
alias updateapp1='cd /var/www/miapp && git pull origin main'
```

Luego recargar la terminal:

```bash
source ~/.bashrc
```

Y usar simplemente:

```bash
updateapp1
```

---

## Buenas prácticas recomendadas

- **Usuario dedicado:** ejecutar todo esto con un usuario no root, dueño de las carpetas de producción y de las claves SSH.
- **Cuenta bot (opcional):** para mayor aislamiento, usar una cuenta de GitHub secundaria dedicada solo a deploy keys, en vez de la cuenta personal.
- **Solo lectura:** las deploy keys deben configurarse siempre como solo lectura, ya que el servidor únicamente necesita hacer `pull`.
- **Script de despliegue (opcional):** si el proyecto requiere pasos adicionales después del pull (build, reinicio de servicio, migraciones), se puede crear un script `deploy.sh` que agrupe esos pasos, pero que siga ejecutándose manualmente:

```bash
#!/bin/bash
cd /var/www/miapp
git pull origin main
# pasos adicionales: build, reinicio de servicio, etc.
```

```bash
chmod +x deploy.sh
./deploy.sh
```

---

## Resumen de comandos clave

| Acción | Comando |
|---|---|
| Generar clave SSH | `ssh-keygen -t ed25519 -f ~/.ssh/github_deploy` |
| Ver clave pública | `cat ~/.ssh/github_deploy.pub` |
| Probar conexión GitHub | `ssh -T git@github.com` |
| Enlazar carpeta existente | `git init && git remote add origin <url>` |
| Traer y aplicar contenido | `git fetch origin && git checkout -f main` |
| Actualizar producción | `git pull origin main` |

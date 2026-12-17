---
title: "Preparar el entorno"
weight: 20
bookToc: true
---

# Preparar el entorno

Necesitas **Git**, un **editor de texto** y una **cuenta de GitHub**. Git funciona igual en todos los sistemas; el curso usa la terminal de Linux, pero todas las órdenes valen tal cual en Git Bash (Windows) o en la terminal de macOS.

| Opción | Para quién | Notas |
|---|---|---|
| **Debian 13 o Ubuntu** (máquina virtual o equipo real) | Recomendada | Es lo que encontrarás en los servidores. Si ya tienes la máquina `docker-lab` del curso de Docker, te sirve |
| Windows con **Git for Windows** | Si trabajas en Windows | Instala también **Git Bash**, una terminal con las órdenes de Linux |
| macOS | Si trabajas en Mac | Git viene con las herramientas de desarrollo de Xcode |

## Instalar Git

{{< tabs >}}
{{% tab "Debian / Ubuntu" %}}
```bash
sudo apt update
sudo apt install -y git
git --version
```

```text
git version 2.47.3
```
{{% /tab %}}
{{% tab "Windows" %}}
Descarga el instalador de <https://git-scm.com/downloads/win> y acepta las opciones por defecto, salvo estas dos:

- **Default editor**: elige el editor que uses (Visual Studio Code, Notepad++…) en lugar de Vim.
- **Initial branch name**: marca *Override* y escribe `main`.

Después abre **Git Bash** y comprueba la versión con `git --version`.
{{% /tab %}}
{{% tab "macOS" %}}
```bash
xcode-select --install
git --version
```

Si prefieres una versión más reciente, instálala con Homebrew: `brew install git`.
{{% /tab %}}
{{< /tabs >}}

## Configuración mínima

Git firma cada commit con un nombre y un correo. Configúralos **una vez por equipo**:

```bash
git config --global user.name "Tu Nombre"
git config --global user.email "tu-usuario@users.noreply.github.com"
git config --global init.defaultBranch main
git config --global core.editor "nano"      # o "code --wait" si usas VS Code
git config --global pull.rebase false        # lo explicamos en la unidad 5
```

> [!TIP]
> **Tu correo será público.** Todo el que vea tu repositorio verá el correo de tus commits. GitHub te da una dirección privada del tipo `12345678+usuario@users.noreply.github.com` (en *Settings → Emails*). Úsala si no quieres publicar tu correo personal.

## Cuenta de GitHub

1. Crea una cuenta gratuita en <https://github.com/signup>. Elige un nombre de usuario **profesional**: lo verán las empresas cuando busques trabajo.
2. Activa la **verificación en dos pasos** (*Settings → Password and authentication*). GitHub la exige a quien contribuye código.
3. En la unidad 5 crearás una **clave SSH** para subir cambios sin escribir contraseñas.

> [!NOTE]
> Si eres alumno o profesor, puedes pedir el **GitHub Student Developer Pack** o **GitHub Education** con tu correo del centro: no es necesario para el curso, pero da acceso a herramientas gratuitas.

## Editor

Cualquier editor vale. **Visual Studio Code** es cómodo porque muestra los conflictos con botones («Accept Current», «Accept Incoming») y el estado de Git en la barra lateral, pero aprende primero las órdenes: el editor hace lo mismo que ellas, y cuando algo falle necesitarás entender qué ha pasado.

## Comprobación final

```bash
git config --global --list
```

```text
user.name=Tu Nombre
user.email=tu-usuario@users.noreply.github.com
init.defaultbranch=main
core.editor=nano
pull.rebase=false
```

Si ves tus datos, estás listo para la [unidad 1](/ud01-que-es-git/ud01-teoria/).

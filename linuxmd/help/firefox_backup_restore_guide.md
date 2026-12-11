# Firefox Dotfiles Backup & Restore Guide (Linux)

Esta guía te permite respaldar tu configuración, preferencias y extensiones de Firefox en un repositorio privado de GitHub y restaurarlos en otro equipo Linux, ejecutando todo directamente desde la terminal con Firefox cerrado.

---

## Parte 1: Respaldar desde el equipo actual (Backup)

### 1. Crear el repositorio privado en GitHub
1. Entra en [GitHub](https://github.com) y crea un nuevo repositorio.
2. Asígnale un nombre en inglés, por ejemplo: `firefox-dotfiles`.
3. Márcalo como **Private**.
4. Créalo **vacío** (no marques *Add a README*, *Add .gitignore* ni *Choose a license*) para evitar conflictos en el primer `push`.

---

### 2. Cerrar Firefox por completo
Asegúrate de que no haya procesos de Firefox activos para evitar que los archivos de configuración estén bloqueados o a medio escribir:

```bash
pkill -f firefox
```

Verifica que no quede ningún proceso corriendo:

```bash
pgrep -fa firefox
```
*(Si no devuelve ninguna salida, Firefox está completamente cerrado).*

---

### 3. Localizar y entrar en tu carpeta de perfil
En Linux, los perfiles de Firefox suelen ubicarse en `~/.mozilla/firefox/` (o en `~/.var/app/org.mozilla.firefox/.mozilla/firefox/` si usas Flatpak, y `~/snap/firefox/common/.mozilla/firefox/` si usas Snap).

Lista los perfiles disponibles y entra en tu carpeta principal (normalmente termina en `.default-release`):

```bash
ls -la ~/.mozilla/firefox/
cd ~/.mozilla/firefox/*.default-release
```

*(Si tienes más de un perfil `.default-release`, revisa el archivo `~/.mozilla/firefox/profiles.ini` para confirmar cuál está marcado con `Default=1` y entra en esa ruta exacta).*

---

### 4. Crear el `.gitignore` seguro
Dentro de la carpeta del perfil, crea el archivo `.gitignore` para ignorar todo por defecto (cookies, contraseñas, historial, cachés) y permitir únicamente la configuración y extensiones:

```bash
cat << 'EOF' > .gitignore
# 1. Ignore EVERYTHING by default to prevent leaking sensitive data
*

# 2. Allow .gitignore itself and repository documentation
!.gitignore
!README.md

# 3. Firefox preferences and advanced configuration
!user.js
!prefs.js
!handlers.json
!containers.json
!search.json.mozlz4

# 4. UI customization (userChrome.css / userContent.css)
!chrome/
!chrome/**

# 5. Installed extensions and metadata
!extensions.json
!addonStartup.json.lz4
!extension-preferences.json
!extensions/
!extensions/**
EOF
```

---

### 5. Inicializar Git y auditar los archivos antes de subir
Inicializa el repositorio en la carpeta de perfil y comprueba exactamente qué archivos serán rastreados:

```bash
git init
git status
```

**Verificación de seguridad:** Asegúrate de que en la lista de archivos *untracked* **NO** aparezcan archivos como `cookies.sqlite`, `places.sqlite`, `logins.json`, `key4.db`, `sessionstore.jsonlz4` ni la carpeta `storage/`. Solo deben aparecer `.gitignore`, `prefs.js`, `extensions.json`, `extensions/`, etc.

---

### 6. Subir el respaldo a GitHub
Añade los archivos, crea el primer *commit* en inglés y súbelo a tu repositorio privado (sustituye `tu-usuario` por tu nombre de usuario de GitHub):

```bash
git add .
git commit -m "Initial backup of Firefox configuration and extensions"
git branch -M main
git remote add origin git@github.com:tu-usuario/firefox-dotfiles.git
git push -u origin main
```

*(Nota: Si usas HTTPS en lugar de SSH, cambia la URL del remote por `https://github.com/tu-usuario/firefox-dotfiles.git`).*

---

## Parte 2: Restaurar en otro equipo Linux (Restore)

### 1. Generar la estructura base de Firefox (si es una instalación nueva)
Si acabas de instalar Firefox en el nuevo equipo y nunca lo has abierto, ejecútalo en segundo plano unos segundos para que genere su carpeta de perfil y ciérralo inmediatamente:

```bash
firefox --headless &
sleep 3
pkill -f firefox
```

Verifica que se haya creado la carpeta del perfil:

```bash
ls -la ~/.mozilla/firefox/
```

---

### 2. Clonar tu repositorio privado en una carpeta temporal
Clona el repositorio con tu respaldo en `/tmp`:

```bash
git clone git@github.com:tu-usuario/firefox-dotfiles.git /tmp/firefox-dotfiles
```

---

### 3. Copiar la configuración y el historial de Git al nuevo perfil
Entra en la carpeta de perfil recién creada en el nuevo equipo y copia todo el contenido del respaldo (incluyendo archivos ocultos como `.git` y `.gitignore` para poder seguir actualizando el repo desde este PC):

```bash
cd ~/.mozilla/firefox/*.default-release
cp -a /tmp/firefox-dotfiles/. .
rm -rf /tmp/firefox-dotfiles
```

---

### 4. Abrir Firefox y comprobar
Abre Firefox normalmente desde la terminal o desde tu lanzador de aplicaciones:

```bash
firefox &
```

Tus extensiones, preferencias, motores de búsqueda y ajustes de interfaz estarán listos tal como los dejaste.

---

## Mantenimiento futuro (Actualizar respaldo)

Cada vez que instales una extensión nueva o modifiques ajustes en Firefox, cierra el navegador y actualiza tu repositorio con estos comandos:

```bash
pkill -f firefox
cd ~/.mozilla/firefox/*.default-release
git status
git add .
git commit -m "Update Firefox configuration and extensions"
git push
```
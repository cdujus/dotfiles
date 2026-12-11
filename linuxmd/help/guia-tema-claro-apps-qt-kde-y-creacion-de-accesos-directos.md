# Forzar tema claro en una app concreta (KDE Plasma) y crear su acceso directo

Guía general para cuando **una aplicación (Qt) hereda el tema oscuro de Plasma** y
quieres que se vea clara **sin cambiar el tema global** del sistema.

Ejemplo real: Cisco Packet Tracer 9.0.1 (AppImage en `/opt/pt/`), pero sirve para
cualquier app Qt 6.5+.

---

## 1. Por qué pasa

Las versiones recientes de Qt leen la preferencia de modo oscuro del escritorio
(plugin de KDE y portal D-Bus). Aunque fuerces el estilo Fusion, la app se adapta al
modo oscuro y deja partes en oscuro.

## 2. El comando que lo resuelve

```bash
QT_QPA_PLATFORMTHEME=generic <programa> -style Fusion
```

- `QT_QPA_PLATFORMTHEME=generic` -> salta el plugin de KDE, no lee el tema oscuro.
- `-style Fusion` -> estilo Fusion de Qt, con paleta clara por defecto.

Solo afecta a esa ejecución. El resto de apps y el tema de Plasma no cambian.

Ejemplo:

```bash
QT_QPA_PLATFORMTHEME=generic /opt/pt/packettracer.AppImage -style Fusion
```

Pruébalo siempre primero en terminal. Si funciona, crea el acceso directo.

---

## 3. Crear el acceso directo (la parte importante)

Un acceso directo en Linux es un archivo `.desktop`. Los de tu usuario viven en:

```
~/.local/share/applications/
```

y **tienen prioridad** sobre los de `/usr/share/applications/` (que no conviene tocar,
porque se pierden al actualizar).

### 3.1 Averiguar cómo se lanza la app

Necesitas la ruta/comando del programa. Formas de encontrarla:

```bash
which nombre-app
grep -ri "^Exec" /usr/share/applications/*nombre* ~/.local/share/applications/*nombre* 2>/dev/null
```

La segunda te enseña exactamente qué comando usa el lanzador original del menú.
Si es un AppImage, la ruta termina en `.AppImage`.

### 3.2 Plantilla del `.desktop`

```bash
mkdir -p ~/.local/share/applications
cat > ~/.local/share/applications/nombre-app-light.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=Nombre de la App (claro)
Exec=env QT_QPA_PLATFORMTHEME=generic /RUTA/AL/PROGRAMA -style Fusion %f
Icon=nombre-del-icono
Terminal=false
Categories=Utility;
StartupNotify=true
EOF
update-desktop-database ~/.local/share/applications
```

Ejemplo completo (Packet Tracer):

```bash
cat > ~/.local/share/applications/packettracer-light.desktop << 'EOF'
[Desktop Entry]
Type=Application
Name=Cisco Packet Tracer 9.0.1
Exec=env QT_QPA_PLATFORMTHEME=generic /opt/pt/packettracer.AppImage -style Fusion %f
Icon=packettracer
Terminal=false
Categories=Education;Network;
StartupNotify=true
EOF
update-desktop-database ~/.local/share/applications
```

### 3.3 Qué significa cada línea

| Campo             | Para qué sirve                                                        |
|-------------------|------------------------------------------------------------------------|
| `Type=Application`| Indica que es un lanzador de programa.                                 |
| `Name=`           | Nombre que aparece en el menú.                                         |
| `Exec=`           | Comando que se ejecuta. Aquí va `env VARIABLE=valor` + ruta + argumentos. |
| `Icon=`           | Nombre del icono del tema, o ruta absoluta a un `.png`/`.svg`.         |
| `Terminal=false`  | `true` si la app necesita abrirse dentro de una terminal.              |
| `Categories=`     | Categoría del menú (Utility, Network, Development, Education...).     |
| `StartupNotify=`  | Muestra el indicador de carga al abrir.                                |
| `%f`              | Se sustituye por el archivo que abras con la app (déjalo al final).    |

Punto clave: **las variables de entorno van en `Exec=` con `env`**, por ejemplo
`Exec=env VAR=valor programa`. Si lo escribes sin `env`, el menú no lo interpreta.

### 3.4 Elegir el icono

Si no sabes qué icono usar, mira el del lanzador original:

```bash
grep -i "^Icon" /usr/share/applications/*nombre*.desktop
```

Copia ese valor a `Icon=`. También puedes poner una ruta absoluta:

```
Icon=/opt/app/icon.png
```

### 3.5 Atajo: copiar el `.desktop` original y editarlo

```bash
cp /usr/share/applications/nombre-app.desktop ~/.local/share/applications/nombre-app-light.desktop
nano ~/.local/share/applications/nombre-app-light.desktop
```

Solo cambia la línea `Exec=` para añadir `env QT_QPA_PLATFORMTHEME=generic` delante
y `-style Fusion` al final del comando (antes de `%f`). Cambia también `Name=` para
distinguirlo del original.

### 3.6 Comprobar y refrescar el menú

```bash
desktop-file-validate ~/.local/share/applications/nombre-app-light.desktop
update-desktop-database ~/.local/share/applications
kbuildsycoca6      # Plasma 6  (en Plasma 5: kbuildsycoca5)
```

`desktop-file-validate` (paquete `desktop-file-utils`) avisa de errores de sintaxis.
Si no ves la entrada en el menú, cierra y vuelve a abrir el lanzador, o ejecuta
`kbuildsycoca6 --noincremental`.

### 3.7 Ocultar la entrada original (para no tener duplicados)

Opción rápida: clic derecho en la entrada original del menú -> "Editar aplicación"
-> ocultar. Si el editor no guarda, copia el `.desktop` original a tu carpeta de
usuario con el **mismo nombre de archivo** y añade:

```
NoDisplay=true
```

### 3.8 Otros sitios donde poner el acceso directo

- **Escritorio:** copia el `.desktop` a `~/Escritorio/` (o `~/Desktop/`) y dale
  permisos: `chmod +x ~/Escritorio/nombre-app-light.desktop`.
- **Barra de tareas:** abre el menú de aplicaciones, clic derecho en la entrada ->
  "Anclar al gestor de tareas".

---

## 4. Aviso sobre el editor de menú (KMenuEdit)

KMenuEdit permite rellenar "Environment variables" y "Command-line arguments", pero
**a veces no guarda los cambios** (sobre todo con entradas de `/usr/share/applications`).
Si te pasa, no pelees con él: crea el `.desktop` a mano como en el apartado 3.

---

## 5. Alternativas si `generic` no funciona

### A) Bloquear el portal D-Bus que informa del modo oscuro

```bash
DBUS_SESSION_BUS_ADDRESS=disabled: QT_QPA_PLATFORMTHEME= programa -style Fusion
```

### B) qt5ct / qt6ct (paleta propia para Qt)

```bash
sudo apt install qt5ct qt6ct
```

1. Ejecuta `qt6ct` (o `qt5ct` si la app usa Qt 5).
2. Appearance: Style = **Fusion**, Palette = **Custom** con un esquema claro.
3. Apply -> OK.
4. Lanza con `QT_QPA_PLATFORMTHEME=qt6ct programa`.

No cambia el tema global: solo afecta a apps lanzadas con esa variable. El aviso
"The application is not configured correctly" se puede ignorar. Si la app trae su
propio Qt empaquetado, puede ignorar estos plugins.

### C) Cambiar el tema global temporalmente

Ajustes del sistema -> Apariencia -> Tema global -> Brisa claro. Abre la app y
vuelve al tema oscuro. Muchas apps conservan los colores con los que arrancaron.

### D) App en Flatpak

```bash
flatpak override --user --env=QT_STYLE_OVERRIDE=Fusion --env=QT_QPA_PLATFORMTHEME=generic ID.de.la.app
```

(Saca el ID con `flatpak list`.) Para deshacerlo: `flatpak override --user --reset ID.de.la.app`.

---

## 6. Si la app no es Qt sino GTK

Para forzar tema claro en una app GTK concreta:

```bash
GTK_THEME=Adwaita:light programa
```

Y en el `.desktop`: `Exec=env GTK_THEME=Adwaita:light /ruta/programa %f`.

---

## 7. Qué NO hacer

No definas `QT_QPA_PLATFORMTHEME` de forma global (`/etc/environment`, `~/.profile`,
variables de entorno de Plasma): afectaría a **todas** las apps Qt.

## 8. Deshacerlo todo

```bash
rm ~/.local/share/applications/nombre-app-light.desktop
update-desktop-database ~/.local/share/applications
# Si instalaste qt5ct/qt6ct y ya no los quieres:
sudo apt remove qt5ct qt6ct
rm -rf ~/.config/qt5ct ~/.config/qt6ct
```

---

## Resumen rápido

1. Prueba en terminal: `QT_QPA_PLATFORMTHEME=generic programa -style Fusion`
2. Si funciona, crea `~/.local/share/applications/app-light.desktop` con
   `Exec=env QT_QPA_PLATFORMTHEME=generic /ruta/programa -style Fusion %f`
3. `update-desktop-database ~/.local/share/applications` y `kbuildsycoca6`
4. Usa la entrada nueva del menú.

Para leerla: `glow guia-tema-claro-apps-qt-kde.md`

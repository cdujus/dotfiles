# Desactivar el teclado táctil (virtual) en SDDM

## Síntoma

En la pantalla de login de SDDM aparece solo un teclado en pantalla al tocar un campo de texto, aunque el tema no tenga nada relacionado con teclados.

## Causa

No lo pone el tema. Lo activa el método de entrada que SDDM carga (`InputMethod`), normalmente por un valor por defecto de la distro o un archivo en `/usr/lib/sddm/sddm.conf.d/`.

Editar `theme.conf` o el QML del tema no sirve en este caso. Se puede comprobar con:

```bash
grep -rin "keyboard" /usr/share/sddm/themes/<tema>/
```

Si no devuelve nada, el tema no tiene relación.

## Solución que funcionó

Crear un archivo de configuración cuyo nombre vaya **al final del orden alfabético**, porque SDDM aplica los archivos en orden y el último gana:

```bash
sudo mkdir -p /etc/sddm.conf.d
sudo nano /etc/sddm.conf.d/zz-novkbd.conf
```

Contenido:

```ini
[General]
InputMethod=
```

(El valor se deja vacío a propósito.)

Aplicar los cambios:

```bash
sudo systemctl restart sddm
```

Esto cierra la sesión actual. También se puede reiniciar el equipo.

## Revertirlo

```bash
sudo rm /etc/sddm.conf.d/zz-novkbd.conf
sudo systemctl restart sddm
```

## Si no funcionara en otra ocasión

1. **Buscar dónde se activa**:
   ```bash
   grep -rniE "inputmethod|virtualkeyboard|maliit|CompositorCommand" /etc/sddm.conf /etc/sddm.conf.d/ /usr/lib/sddm/sddm.conf.d/ 2>/dev/null
   ```
   Si aparece `InputMethod=qtvirtualkeyboard` (o `maliit`) en algún archivo, dejarlo vacío ahí también.

2. **Greeter en Wayland (kwin)**: si `CompositorCommand=` en la sección `[Wayland]` lleva `--inputmethod`, `--virtualkeyboard` o `maliit`, quitar esa parte del comando.

3. **Variable de entorno**:
   ```bash
   grep -rn "QT_IM_MODULE" /etc/sddm.conf /etc/sddm.conf.d/ /usr/lib/sddm/sddm.conf.d/ /etc/environment 2>/dev/null
   ```
   Si aparece `QT_IM_MODULE=qtvirtualkeyboard`, quitarla o dejarla vacía.

4. **Desinstalar el paquete del teclado virtual** (revisar antes qué más arrastra):
   - Arch/Manjaro: `sudo pacman -Rns qt5-virtualkeyboard qt6-virtualkeyboard`
   - Debian/Ubuntu: `sudo apt remove qml-module-qtquick-virtualkeyboard`
   - Fedora: `sudo dnf remove qt5-qtvirtualkeyboard qt6-qtvirtualkeyboard`

## Si el teclado lo pone el propio tema

Algunos temas tienen su propia opción (el nombre varía según el tema):

- Mirar el archivo que indica el tema:
  ```bash
  grep ConfigFile /usr/share/sddm/themes/<tema>/metadata.desktop
  ```
- Buscar la opción dentro de ese archivo (por ejemplo `HideVirtualKeyboard="true"` en sddm-astronaut-theme).
- Si no hay opción, comentar el bloque `InputPanel { ... }` y el botón asociado en `Main.qml` (haciendo antes una copia `.bak`).

## Probar un tema sin reiniciar

```bash
sddm-greeter --test-mode --theme /usr/share/sddm/themes/<tema>
```

# Instalar OpenTabletDriver (OTD) en Debian 13 (X11)

Guía para repetir la instalación en una instalación nueva. Léela con:

```
glow guia-opentabletdriver-debian13.md
```

**Orden importante:** primero .NET, después OTD. Si instalas el `.deb` de OTD
sin tener `dotnet-runtime-8.0`, el paquete queda a medias y apt se niega a
instalar nada más (error `Unmet dependencies`).

---

## 1. Añadir el repositorio de Microsoft

```
wget https://packages.microsoft.com/config/debian/13/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb
rm packages-microsoft-prod.deb
sudo apt update
```

Esto **solo añade el repo**, todavía no instala .NET.

## 2. Instalar el runtime de .NET 8

```
sudo apt install dotnet-runtime-8.0
dotnet --list-runtimes
```

Debe aparecer `Microsoft.NETCore.App 8.x.x`.

> Si en la página de releases de OTD piden otra versión de .NET, instala esa.

## 3. Instalar OpenTabletDriver

Descarga `OpenTabletDriver.deb` desde las releases de GitHub
(`OpenTabletDriver/OpenTabletDriver`) e instálalo con apt para que resuelva
dependencias:

```
sudo apt install ./OpenTabletDriver.deb
```

El paquete incluye las reglas udev y el servicio de usuario.

## 4. Lista negra de los módulos en conflicto

Los módulos `wacom` y `hid_uclogic` del kernel pelean con OTD por la tableta.

```
echo -e "blacklist wacom\nblacklist hid_uclogic" | sudo tee /etc/modprobe.d/blacklist-opentabletdriver.conf
```

Descárgalos ahora sin reiniciar (si dice que no están cargados, es normal):

```
sudo rmmod wacom hid_uclogic
```

Si dice que está en uso: desconecta la tableta, repite y vuelve a conectarla.

## 5. Cargar `uinput`

OTD lo necesita para emular el ratón/lápiz.

```
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf
```

## 6. Recargar udev y activar el servicio

```
sudo udevadm control --reload-rules && sudo udevadm trigger
systemctl --user enable --now opentabletdriver.service
```

Abre la interfaz:

```
opentabletdriver.gui
```

(o `otd-gui`, según la versión). Comprueba que detecta la tableta.

---

## Configuración recomendada para osu! en X11

- Usa **Absolute Mode**.
- Con varios monitores, la tableta se mapea a todo el escritorio virtual. Dos opciones:
  - Ajustar en la GUI de OTD: *Output → Display area* con el ancho/alto del monitor y su desplazamiento.
  - O mapearlo con X11:

    ```
    xinput list
    xinput map-to-output "OpenTabletDriver Virtual Artist Tablet" DP-1
    ```

    (cambia `DP-1` por tu salida, que ves con `xrandr`).
- Si el cursor va desplazado: el área de salida no coincide con la resolución real, o osu! está en otro monitor.
- En osu!, deja **Raw input desactivado** salvo que el cursor se comporte raro.

---

## Configuración en Wayland

Los pasos 1 a 6 son idénticos en Wayland. Solo cambia el mapeo de la tableta.

- **`xinput` no funciona en Wayland.** No uses `xinput map-to-output`.
  El mapeo al monitor se hace desde la GUI de OTD (*Output → Display area*)
  con el ancho, alto y desplazamiento de tu monitor.
- **Varios monitores:** el desplazamiento depende de cómo los tengas
  colocados en tu entorno (GNOME, KDE, etc.), así que hay que probar valores.
- **KDE Plasma:** además puedes asignar la tableta a un monitor desde
  *Preferencias del sistema → Tableta de dibujo*, y eso sí funciona en Wayland.
- **Modo de salida:** suele ir mejor *Artist Mode* (dispositivo virtual de
  tableta). Para osu! sigue siendo recomendable el mapeo absoluto.
- **osu! va por XWayland** (Wine no es nativo de Wayland), así que el cursor
  puede ir algo desplazado o comportarse distinto que en X11. Suele arreglarse
  reajustando el área en OTD.
- No todos los compositores se comportan igual con el mapeo; si algo falla,
  anota tu entorno de escritorio y prueba primero el ajuste desde su propio
  panel de tableta.

---

## Solución de problemas

### `Unmet dependencies` / `dotnet-runtime-8.0 ... not going to be installed`

Casi siempre es que `opentabletdriver` quedó instalado a medias (por un
`dpkg -i` sin .NET). Solución:

```
sudo dpkg --remove --force-depends opentabletdriver
sudo apt install dotnet-runtime-8.0
sudo apt install ./OpenTabletDriver.deb
```

Si el primer comando falla: `sudo apt remove opentabletdriver`.

### La GUI no abre

Lánzala desde la terminal para ver el error real:

```
opentabletdriver.gui
```

Comprueba el demonio:

```
systemctl --user status opentabletdriver.service
journalctl --user -u opentabletdriver.service -e
```

### Alternativa sin apt: script `dotnet-install`

Si el repo de Microsoft da problemas:

```
wget https://dot.net/v1/dotnet-install.sh
chmod +x dotnet-install.sh
sudo ./dotnet-install.sh --runtime dotnet --channel 8.0 --install-dir /usr/share/dotnet
sudo ln -sf /usr/share/dotnet/dotnet /usr/bin/dotnet
dotnet --list-runtimes
```

Como apt no sabrá que .NET está instalado, instala OTD ignorando la dependencia:

```
sudo dpkg --force-depends -i OpenTabletDriver.deb
```

Y sigue desde el paso 4.

### Alternativa: Flatpak

```
flatpak install flathub net.opentabletdriver.OpenTabletDriver
```

El runtime va incluido, pero los permisos de dispositivos dan más guerra y las
reglas udev hay que instalarlas a mano en el sistema.

---

## Resumen rápido (todo seguido)

```
# 1-2. .NET
wget https://packages.microsoft.com/config/debian/13/packages-microsoft-prod.deb -O packages-microsoft-prod.deb
sudo dpkg -i packages-microsoft-prod.deb && rm packages-microsoft-prod.deb
sudo apt update
sudo apt install dotnet-runtime-8.0

# 3. OTD
sudo apt install ./OpenTabletDriver.deb

# 4-5. Módulos
echo -e "blacklist wacom\nblacklist hid_uclogic" | sudo tee /etc/modprobe.d/blacklist-opentabletdriver.conf
sudo rmmod wacom hid_uclogic
sudo modprobe uinput
echo uinput | sudo tee /etc/modules-load.d/uinput.conf

# 6. Servicio
sudo udevadm control --reload-rules && sudo udevadm trigger
systemctl --user enable --now opentabletdriver.service
opentabletdriver.gui
```

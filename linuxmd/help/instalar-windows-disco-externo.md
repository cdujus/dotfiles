# Instalar Windows en un SSD externo (o en un PC) por terminal

Procedimiento para instalar Windows aplicando la imagen a mano con `diskpart`, `dism` y `bcdboot`. Evita el aviso de "no se puede instalar en USB" y las comprobaciones de TPM/Secure Boot del instalador gráfico.

---

## Requisitos

- Un SSD externo (USB 3.0 o superior, 64 GB o más). **Se borrará por completo.**
- Una ISO de Windows.
- Un PC o una máquina Linux con QEMU (ver Parte A) o un pendrive de instalación (ver Parte B).
- Una licencia de Windows (sin activar funciona con limitaciones).

---

## Alternativa rápida: Rufus (solo desde Windows)

1. Abrir Rufus y elegir el SSD en "Dispositivo" (activar "Mostrar discos duros USB" si no aparece).
2. Pulsar SELECCIONAR y elegir la ISO.
3. En "Opción de imagen" elegir **Windows To Go**.
4. Esquema de partición **GPT**, sistema de destino **UEFI (sin CSM)**.
5. Pulsar EMPEZAR y esperar entre 15 y 40 minutos.

Si estás en Linux o quieres más control, usa el método manual de abajo.

---

## Parte A: Desde Linux con una máquina virtual (QEMU)

### 1. Instalar herramientas (Debian/Ubuntu)

```bash
sudo apt install qemu-system-x86 ovmf
```

### 2. Identificar y desmontar el SSD

No hace falta formatearlo en Linux. Solo desmontarlo:

```bash
lsblk
sudo umount /dev/sdX*
```

Obtener su ID USB:

```bash
lsusb
```

Ejemplo de salida: `ID 0781:5581 SanDisk Corp. Extreme SSD` → vendor `0781`, product `5581`.

> Si dudas cuál es, ejecuta `lsusb` con el SSD desconectado y luego conectado, y fíjate en la línea nueva.

### 3. Arrancar la ISO con el SSD pasado a la VM

Sustituir la ruta de la ISO y los IDs (manteniendo el prefijo `0x`):

```bash
sudo qemu-system-x86_64 -enable-kvm -cpu host -smp 4 -m 4G -machine q35 \
  -drive if=pflash,format=raw,readonly=on,file=/usr/share/OVMF/OVMF_CODE_4M.fd \
  -cdrom /ruta/a/windows.iso -boot d \
  -usb -device qemu-xhci \
  -device usb-host,vendorid=0x0781,productid=0x5581
```

- El nombre del archivo OVMF varía según la distro (`OVMF_CODE.fd`, `OVMF_CODE_4M.fd`...). Buscarlo con `ls /usr/share/OVMF`.
- Pulsar una tecla cuando aparezca "Press any key to boot from CD".

### 4. Continuar en la consola del instalador

En la primera pantalla (idioma) pulsar `Shift + F10` y seguir con la **Parte C**.

---

## Parte B: En un PC real con pendrive de instalación

1. Crear un pendrive de instalación (8 GB o más) con la ISO:
   - Windows: Rufus.
   - Linux: Ventoy, WoeUSB o `dd`:
     ```bash
     sudo dd if=/ruta/windows.iso of=/dev/sdX bs=4M status=progress oflag=sync
     ```
     (`sdX` debe ser el pendrive. Con `dd` a veces no arranca en UEFI; en ese caso usar Ventoy o WoeUSB.)
2. Conectar el SSD externo (o usar el disco interno como destino) y el pendrive.
3. Arrancar desde el pendrive (F12, F10, Esc o F8 según la marca).
4. En la primera pantalla pulsar `Shift + F10` y seguir con la **Parte C**.

---

## Parte C: Comandos en la consola del instalador (`Shift + F10`)

### 1. Particionar el disco destino

```
diskpart
list disk
select disk X
clean
convert gpt
create partition efi size=260
format quick fs=fat32 label="EFI"
assign letter=S
create partition primary
format quick fs=ntfs label="Windows"
assign letter=W
exit
```

> **Cuidado:** `clean` borra todo el disco. Identificar el disco correcto por su tamaño en `list disk`. En un PC con varios discos, comprobar dos veces.

### 2. Localizar la unidad que contiene la ISO / pendrive

El entorno del instalador no tiene `wmic`. Usar:

```
echo list volume | diskpart
```

Buscar la fila de tipo CD-ROM (o el pendrive). Comprobar la letra:

```
dir D:\sources\install.*
```

Probar con otras letras (`E:`, `F:`, `G:`...) hasta ver `install.wim` o `install.esd`. Notas:

- `X:` es el propio entorno de instalación (RAM), no la ISO.
- `S:` y `W:` son las particiones que acabas de crear, ahí no estará el archivo.
- Si el volumen CD-ROM no tiene letra:
  ```
  diskpart
  list volume
  select volume N
  assign letter=Z
  exit
  ```

### 3. Elegir la edición de Windows

```
dism /Get-WimInfo /WimFile:D:\sources\install.wim
```

Si el archivo es `install.esd`, usar ese nombre. Anotar el índice de la edición deseada (Home, Pro...).

### 4. Aplicar la imagen

```
dism /Apply-Image /ImageFile:D:\sources\install.wim /Index:1 /ApplyDir:W:\
```

(Cambiar `D:`, el nombre del archivo y el índice según corresponda.)

### 5. Crear los archivos de arranque (UEFI)

```
bcdboot W:\Windows /s S: /f UEFI
```

Debe mostrar "Archivos de arranque creados correctamente".

### 6. Terminar

- **No continuar con el instalador gráfico** (no pulsar "Instalar ahora"), porque volvería a dar el aviso de USB.
- Apagar con:
  ```
  wpeutil shutdown
  ```
  (o `wpeutil reboot` si es un PC real y quieres reiniciar directamente).
- Si usabas QEMU, cerrar la ventana de la VM y ejecutar en Linux:
  ```bash
  sync
  ```
- Quitar el pendrive/ISO y desconectar el SSD.

---

## Primer arranque

1. Conectar el SSD al PC donde se vaya a usar y reiniciar.
2. Abrir el menú de arranque (F12, F10, Esc o F8) y elegir el SSD (suele aparecer como "UEFI: nombre del disco").
3. Si no aparece, comprobar en la BIOS que el arranque UEFI desde USB está activado. Si sigue sin arrancar, probar a desactivar Secure Boot.
4. Windows hará la configuración inicial (puede reiniciar un par de veces). Si vuelve al menú de arranque, elegir de nuevo el SSD.

### Truco para Windows 11: instalar sin cuenta Microsoft/internet

En la pantalla de configuración inicial pulsar `Shift + F10`, escribir `oobe\bypassnro` y Enter. El equipo reinicia y aparece la opción "No tengo internet".

---

## Resolución de problemas

| Problema | Solución |
|---|---|
| DISM da "Error: 3, el sistema no puede encontrar la ruta" | La letra de unidad es incorrecta. Buscar la correcta (Parte C, paso 2). |
| `'wmic' is not recognized` | Usar `echo list volume \| diskpart`. |
| QEMU no encuentra el dispositivo USB | Comprobar que el SSD está desmontado, que los IDs son correctos, con `0x` delante, y que se usa `sudo`. |
| No arranca desde el SSD | Activar UEFI/USB boot en la BIOS; probar a desactivar Secure Boot. |
| No hay `install.wim` | Buscar `install.esd`; el procedimiento es el mismo. |

---

## Variante para equipos antiguos con BIOS (sin UEFI)

Usar MBR en lugar de GPT y marcar la partición como activa:

```
diskpart
select disk X
clean
create partition primary size=500
format quick fs=ntfs label="System"
active
assign letter=S
create partition primary
format quick fs=ntfs label="Windows"
assign letter=W
exit
```

Aplicar la imagen igual y crear el arranque con:

```
bcdboot W:\Windows /s S: /f BIOS
```

---

## Ventajas e inconvenientes de instalar por terminal

**Ventajas**
- Control total de las particiones.
- Evita el aviso de USB y las comprobaciones de TPM/Secure Boot/RAM de Windows 11.
- Instalación más limpia y rápida; se puede automatizar con un script `.bat`.
- Es la misma técnica que sirve para reparar el arranque.

**Inconvenientes**
- Más riesgo de error: `clean` en el disco equivocado borra datos.
- Sin partición de recuperación (WinRE) por defecto.
- No instala drivers de hardware; Windows usará los genéricos y luego Windows Update.
- Hay que introducir la licencia/activar después. Las licencias digitales vinculadas a otro equipo no se activan solas.

---

## Notas finales

- Windows To Go como función oficial de Microsoft está descontinuada; este método no depende de ella.
- Cada vez que se use el SSD en un equipo distinto, Windows instalará drivers de nuevo (la primera vez es más lento).
- Los Mac con Apple Silicon no pueden arrancar Windows desde un disco externo de esta forma.

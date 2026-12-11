# NVIDIA 580 en Debian 13 (GTX 1060) + KDE Plasma Wayland

Leer en TTY con:  `glow -p nvidia-580-debian13.md`
(o `less nvidia-580-debian13.md` si no tienes glow)

Por que .run: Debian 13 trae el 550, el repo CUDA de NVIDIA para debian13
solo tiene 590/595 (sin Pascal) y el de debian12 tiene la 580 pero con
clave SHA1 que apt rechaza. El instalador .run con DKMS es lo mas fiable.

---

## 0. ANTES de tocar nada (con el escritorio funcionando)

1. Instala dependencias:

```bash
sudo apt install build-essential dkms linux-headers-amd64 pkg-config libglvnd-dev
```

2. Si usas Steam/Wine (32 bits):

```bash
sudo dpkg --add-architecture i386 && sudo apt update
```

3. Descarga el .run de la 580 desde:

```
https://download.nvidia.com/XFree86/Linux-x86_64/
```

   Entra en la ultima carpeta `580.xx.xx` y baja
   `NVIDIA-Linux-x86_64-580.xx.xx.run` a tu $HOME.

4. Comprueba que el archivo esta ahi:

```bash
ls ~/NVIDIA-Linux-x86_64-580*.run
```

5. Usa el kernel estable de Debian (6.12). No actives backports.

---

## 1. Pasar a TTY y parar el escritorio

Pulsa `Ctrl+Alt+F3`, inicia sesion y ejecuta:

```bash
sudo systemctl stop sddm
```

Si no se libera la GPU:

```bash
sudo systemctl isolate multi-user.target
```

---

## 2. Purgar el 550

```bash
sudo apt purge '~nnvidia' 'libnvidia*' 'xserver-xorg-video-nvidia*'
sudo apt autoremove
sudo reboot
```

Tras reiniciar arrancara con nouveau o modo basico. Es normal.

---

## 3. Instalar la 580

Otra vez en TTY (`Ctrl+Alt+F3`):

```bash
sudo systemctl stop sddm
cd ~
sudo sh NVIDIA-Linux-x86_64-580.xx.xx.run --dkms
```

Durante el instalador:

- Elige modulos PROPIETARIOS (la 1060 no soporta los open).
- Acepta registrar con DKMS.
- Acepta bloquear nouveau.
- Si preguntas por 32 bits y los necesitas, aceptalos.
- Secure Boot activo: hay que firmar con MOK o desactivarlo.

---

## 4. Pin: que apt no meta otra version

Crea el archivo:

```bash
sudo nano /etc/apt/preferences.d/nvidia-block
```

Contenido:

```
Package: nvidia-* libnvidia-* xserver-xorg-video-nvidia* libcuda* libegl-nvidia* libgl1-nvidia* libgles-nvidia*
Pin: release *
Pin-Priority: -1
```

Opcional, para fijar el kernel si uno nuevo rompe la compilacion:

```bash
sudo apt-mark hold linux-image-amd64
```

---

## 5. Configurar Wayland

```bash
sudo nano /etc/modprobe.d/nvidia.conf
```

Contenido:

```
options nvidia-drm modeset=1 fbdev=1
options nvidia NVreg_PreserveVideoMemoryAllocations=1
```

Luego:

```bash
sudo update-initramfs -u
sudo systemctl enable nvidia-suspend.service nvidia-resume.service nvidia-hibernate.service
sudo reboot
```

(Si algun servicio no existe, ignora ese error.)

En SDDM, abajo a la izquierda, elige **Plasma (Wayland)**.
Si no aparece:

```bash
sudo apt install plasma-workspace-wayland xwayland
```

---

## 6. Verificar

```bash
nvidia-smi
cat /sys/module/nvidia_drm/parameters/modeset
echo $XDG_SESSION_TYPE
dkms status
```

Esperado:

- nvidia-smi muestra 580.xx y la GTX 1060
- modeset dice `Y`
- sesion dice `wayland`
- dkms lista `nvidia/580.xx ... installed`

---

## 7. Si algo sale mal

Log del instalador:

```bash
less /var/log/nvidia-installer.log
```

Errores del arranque:

```bash
journalctl -b -p err
```

Desinstalar la 580:

```bash
sudo nvidia-uninstall
```

Volver al 550 de Debian (quita antes el pin de apt):

```bash
sudo rm /etc/apt/preferences.d/nvidia-block
sudo apt install nvidia-driver
sudo reboot
```

Sin escritorio y sin nada: la sesion X11 de Plasma y nouveau sirven
como alternativa mientras arreglas el driver.

---

## Atajos utiles en TTY

- Cambiar de TTY: `Ctrl+Alt+F1` ... `F6`
- Volver al grafico: `sudo systemctl start sddm`
- Salir de glow: `q`

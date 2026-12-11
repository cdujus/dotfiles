# Habilitar NVENC en OBS Studio (Flatpak) en Debian 13 con NVIDIA GTX 1060

Esta guía documenta la solución completa para activar y mantener persistente el codificador por hardware **NVIDIA NVENC** (H.264 y HEVC) en **OBS Studio (Flatpak)** bajo **Debian 13 (Trixie)** con una tarjeta gráfica **NVIDIA GeForce GTX 1060** y el controlador propietario rama **580**.

---

## Contexto y causa del problema

1. **Librerías del driver 580:** Con el controlador propietario `580.196.07` instalado en Debian 13, las librerías `libnvidia-encode.so` y `libcuda.so` ya están presentes en el sistema (no es necesario instalar `libnvidia-encode1` de los repositorios oficiales de Debian, que pertenecen a otra rama).
2. **Error `cuda_init_999` en OBS Flatpak:** Al ejecutar OBS en Flatpak, el módulo `obs-nvenc.so` fallaba con `warning: [NVENC] Test process failed: cuda_init_999`. Esto ocurre por dos motivos:
   - El módulo del kernel `nvidia_uvm` (Unified Virtual Memory) no se carga automáticamente en el inicio.
   - Aunque `nvidia_uvm` esté cargado en el kernel (`lsmod`), los nodos de dispositivo `/dev/nvidia-uvm` y `/dev/nvidia-uvm-tools` no se crean hasta que un proceso invoca `nvidia-modprobe`. Como OBS corre dentro del sandbox de Flatpak, no tiene permisos para crear dichos nodos en `/dev`.

---

## Paso 1: Verificar el controlador, librerías y runtime de Flatpak

Antes de aplicar la solución, verifica que el entorno base esté correcto:

1. **Comprobar que el controlador NVIDIA está activo:**
   ```bash
   nvidia-smi
   ```
   Debe mostrar la **NVIDIA GeForce GTX 1060** y la versión del controlador (por ejemplo, `580.196.07`).

2. **Verificar que existen las librerías de codificación y CUDA en el sistema:**
   ```bash
   find /usr -name "libnvidia-encode.so*" -o -name "libcuda.so*" 2>/dev/null
   ```
   Deben aparecer rutas bajo `/usr/lib/x86_64-linux-gnu/` correspondientes a la versión del controlador instalado.

3. **Instalar OBS Studio desde Flathub y sincronizar el runtime NVIDIA:**
   ```bash
   sudo apt update && sudo apt install -y flatpak
   flatpak remote-add --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
   flatpak install -y flathub com.obsproject.Studio
   flatpak update -y
   ```
   Comprueba que el runtime gráfico de NVIDIA coincide con la versión del controlador del host:
   ```bash
   flatpak list | grep -i nvidia
   ```
   *(Ejemplo: `org.freedesktop.Platform.GL.nvidia-580-196-07`).*

---

## Paso 2: Cargar el módulo `nvidia_uvm` de forma permanente

1. **Cargar el módulo manualmente en la sesión actual:**
   ```bash
   sudo modprobe nvidia_uvm
   ```

2. **Configurar la carga automática en cada arranque mediante `systemd-modules-load`:**
   ```bash
   echo "nvidia_uvm" | sudo tee /etc/modules-load.d/nvidia-uvm.conf
   ```

3. **Verificar que la configuración quedó guardada:**
   ```bash
   cat /etc/modules-load.d/nvidia-uvm.conf
   lsmod | grep nvidia_uvm
   ```

---

## Paso 3: Crear automáticamente los nodos `/dev/nvidia-uvm*` al arrancar

Para que el sandbox de Flatpak encuentre los nodos `/dev/nvidia-uvm` y `/dev/nvidia-uvm-tools` desde el primer momento tras reiniciar el equipo, crea un servicio `systemd` que ejecute `nvidia-modprobe -u -c=0` durante el inicio.

1. **Crear y habilitar el servicio `/etc/systemd/system/nvidia-uvm-nodes.service`:**
   ```bash
   sudo tee /etc/systemd/system/nvidia-uvm-nodes.service > /dev/null << 'EOF'
   [Unit]
   Description=Create /dev/nvidia-uvm device nodes for CUDA/NVENC
   After=systemd-modules-load.service

   [Service]
   Type=oneshot
   ExecStart=/usr/bin/nvidia-modprobe -u -c=0
   RemainAfterExit=yes

   [Install]
   WantedBy=multi-user.target
   EOF

   sudo systemctl daemon-reload
   sudo systemctl enable --now nvidia-uvm-nodes.service
   ```

2. **Comprobar el estado del servicio y la existencia de los nodos:**
   ```bash
   systemctl status nvidia-uvm-nodes.service
   ls -l /dev/nvidia-uvm*
   ```
   El servicio debe figurar como `active (exited)` (`status=0/SUCCESS`) y deben existir `/dev/nvidia-uvm` y `/dev/nvidia-uvm-tools` con permisos `crw-rw-rw-`.

---

## Paso 4: Verificación final tras reiniciar

1. Reinicia el sistema (`sudo reboot`).
2. Comprueba desde terminal que OBS detecta correctamente NVENC sin ejecutar ningún comando previo:
   ```bash
   flatpak run com.obsproject.Studio 2>&1 | grep -i -E "nvenc|cuda|nvidia"
   ```
   Salida esperada:
   ```text
   info: [obs-nvenc] NVENC version: 13.0 (compiled) / 13.0 (driver), CUDA driver version: 13.0, AV1 supported: false
   info: 	- obs_nvenc_h264_tex (NVIDIA NVENC H.264)
   info: 	- obs_nvenc_hevc_tex (NVIDIA NVENC HEVC)
   ```
3. En OBS Studio, entra en **Ajustes → Salida**, selecciona **Modo de salida: Avanzado** y elige **NVIDIA NVENC H.264** o **NVIDIA NVENC HEVC** en el desplegable **Codificador de vídeo**.
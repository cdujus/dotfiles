# Packet Tracer 8.2.2 en distrobox (Ubuntu 22.04)

Guía para repetir la instalación si hay que recrear el contenedor.

## 1. Requisitos en el host

Instalar distrobox y un motor de contenedores (Podman o Docker):

```bash
# Fedora
sudo dnf install distrobox podman

# Debian/Ubuntu
sudo apt install distrobox podman
```

Descargar desde NetAcad (hace falta cuenta) el paquete:

```
CiscoPacketTracer822_amd64_signed.deb
```

Dejarlo en `~/Descargas` (el contenedor comparte el home).

## 2. Crear y entrar en el contenedor

```bash
distrobox create --name pt --image ubuntu:22.04
distrobox enter pt
```

## 3. Instalar Packet Tracer (dentro del contenedor)

```bash
cd ~/Descargas
sudo apt update
sudo apt install ./CiscoPacketTracer822_amd64_signed.deb
```

Aceptar la licencia (EULA) cuando la pida.

## 4. Instalar dependencias

El `.deb` no declara bien todas sus dependencias y la imagen es mínima, así que hay que instalarlas a mano.

### Librerías de Qt5

```bash
sudo apt install -y libqt5xml5 libqt5network5 libqt5networkauth5 libqt5core5a \
  libqt5gui5 libqt5widgets5 libqt5multimedia5 libqt5multimedia5-plugins \
  libqt5websockets5 libqt5webkit5 libqt5svg5 libqt5script5 libqt5scripttools5 \
  libqt5sql5 libqt5opengl5 libqt5printsupport5 libqt5dbus5 libqt5concurrent5 \
  libqt5xmlpatterns5 libqt5webenginecore5 libqt5webenginewidgets5 libqt5qml5 \
  libqt5quick5 libqt5quickwidgets5 libqt5texttospeech5
```

### Librerías xcb, audio y utilidades

```bash
sudo apt install -y libxcb-xinerama0 libxcb-icccm4 libxcb-image0 libxcb-keysyms1 \
  libxcb-render-util0 libxcb-shape0 libxcb-xkb1 libxkbcommon-x11-0 libxkbfile1 \
  libxcb-cursor0 libnss3 libxss1 libxtst6 libasound2 libglu1-mesa \
  libxcomposite1 libxdamage1 libxrandr2 libxi6 libxkbcommon0 fonts-dejavu-core
```

### Mesa (necesario incluso para renderizado por software)

```bash
sudo apt install -y libgl1-mesa-dri libglx-mesa0 libgl1 libegl1 libegl-mesa0 \
  libgbm1 mesa-utils x11-utils
```

### Comprobar que no falta ninguna librería

```bash
ldd /opt/pt/bin/PacketTracer | grep "not found"
```

La salida debe quedar vacía. Si aparece alguna, buscar su paquete con `apt-file`:

```bash
sudo apt install -y apt-file && sudo apt-file update
apt-file search libNombre.so.5
```

> **Nota sobre OpenSSL:** Packet Tracer trae sus propias `libssl.so.1.1` y `libcrypto.so.1.1` en `/opt/pt/bin`. **No** instalar `libssl1.1` del sistema: mezclar ambos juegos provoca el error `undefined symbol: EVP_idea_cbc`. La solución es usar `LD_LIBRARY_PATH=/opt/pt/bin` (ya incluido en el lanzador).

## 5. Lanzador con las variables necesarias

Dentro del contenedor, reescribir `/usr/local/bin/packettracer`:

```bash
sudo tee /usr/local/bin/packettracer > /dev/null <<'EOF'
#!/bin/bash
cd /opt/pt/bin
export LD_LIBRARY_PATH=/opt/pt/bin:$LD_LIBRARY_PATH
export LIBGL_ALWAYS_SOFTWARE=1
export QT_QPA_PLATFORMTHEME=generic
export QT_QPA_PLATFORM=xcb
export QTWEBENGINE_CHROMIUM_FLAGS="--disable-gpu --no-sandbox"
exec ./PacketTracer "$@"
EOF
sudo chmod +x /usr/local/bin/packettracer
```

Este lanzador no redirige la salida a `/dev/null`, así que los errores se ven en la terminal.

Probar desde el host:

```bash
distrobox enter pt -- /usr/local/bin/packettracer
```

## 6. Acceso directo en el menú del host

`distrobox-export --app` no encontró el `.desktop` original, así que se crea uno propio. Como el home se comparte, basta con dejarlo en `~/.local/share/applications`:

```bash
mkdir -p ~/.local/share/applications ~/.local/share/icons
cp /opt/pt/art/app.png ~/.local/share/icons/packettracer.png

cat > ~/.local/share/applications/packettracer.desktop <<'EOF'
[Desktop Entry]
Type=Application
Name=Packet Tracer 8.2.2
Exec=distrobox enter pt -- /usr/local/bin/packettracer %f
Icon=packettracer
Terminal=false
StartupNotify=true
Categories=Education;Network;
MimeType=application/x-pkt;application/x-pka;application/x-pkz;application/x-pks;application/x-pksz;
EOF

update-desktop-database ~/.local/share/applications
```

Si el icono no aparece, cerrar sesión y volver a entrar.

## Dónde se guardan los accesos directos

| Ruta | Uso |
|------|-----|
| `~/.local/share/applications/` | Accesos directos del usuario (visibles en host y contenedor) |
| `~/.local/share/icons/` | Iconos del usuario |
| `/usr/share/applications/` | Accesos directos del sistema (dentro del contenedor, el host no los ve) |

## Solución de problemas

| Síntoma | Causa | Solución |
|---------|-------|----------|
| `error while loading shared libraries: libQt5...` | Falta una librería de Qt | Instalar el paquete (paso 4) |
| `libssl.so.1.1: undefined symbol: EVP_idea_cbc` | Mezcla de OpenSSL del sistema y de Packet Tracer | Usar `LD_LIBRARY_PATH=/opt/pt/bin` y desinstalar `libssl1.1` |
| `No suitable graphics backend found` | Falta Mesa | Instalar los paquetes Mesa del paso 4 |
| `Segmentation fault` con `glXCreatePbuffer failed` | Intenta usar GPU / driver `nouveau` | `LIBGL_ALWAYS_SOFTWARE=1` y `--disable-gpu` en los flags de WebEngine |
| Segfault aun con lo anterior | Falta el tema de plataforma | `QT_QPA_PLATFORMTHEME=generic` |
| Aviso `Qt WebEngine resources not found` | Aviso inofensivo | Ignorar |
| Aviso `failed to create drawable` | Aviso inofensivo con renderizado por software | Ignorar |
| `distrobox-export: cannot find any desktop files` | Fallo de distrobox con este `.desktop` | Usar el `.desktop` propio del paso 6 |

## Comando manual de emergencia

Si el lanzador falla, este comando arranca siempre (desde `/opt/pt/bin` dentro del contenedor):

```bash
LD_LIBRARY_PATH=/opt/pt/bin LIBGL_ALWAYS_SOFTWARE=1 QT_QPA_PLATFORMTHEME=generic \
QT_QPA_PLATFORM=xcb QTWEBENGINE_CHROMIUM_FLAGS="--disable-gpu --no-sandbox" ./PacketTracer
```

## Borrar todo

```bash
distrobox rm pt --force
rm ~/.local/share/applications/packettracer.desktop ~/.local/share/icons/packettracer.png
```

# Diagnóstico de problemas en Linux: método general

Guía para investigar cualquier fallo del sistema, especialmente los que aparecen
**después de instalar o actualizar algo**. Los ejemplos usan Debian/systemd, pero el
método sirve en cualquier distro (al final hay equivalentes para Arch y Fedora).

**Caso real que inspira la guía:** al arrancar aparecían errores de audio
(`Device or resource busy`). La causa era `fluidsynth`, instalado de forma
automática como dependencia al instalar Lutris + Wine.

---

## 0. La idea central

Casi todo problema se resuelve respondiendo estas cuatro preguntas, en orden:

1. **¿Qué dice exactamente el error?** (leerlo bien, sin interpretarlo a la ligera)
2. **¿Quién lo causa?** (qué proceso, servicio, archivo o paquete)
3. **¿Cuándo empezó?** (qué cambió justo antes)
4. **¿Por qué ocurrió?** (cómo llegó ahí: dependencia, configuración, actualización)

Y después: **corregirlo de forma duradera** y **comprobar que se arregló**.

---

## 1. Encontrar los mensajes: logs

### El diario de systemd (`journalctl`)

```bash
journalctl -b                    # todo el arranque actual
journalctl -b -1                 # el arranque anterior
journalctl -b -p err             # solo errores (y peores) de este arranque
journalctl -b -p warning         # advertencias y peores
journalctl -u nombre.service     # solo un servicio
journalctl --user -b             # servicios de TU usuario (audio, escritorio...)
journalctl -k                    # solo mensajes del kernel
journalctl -f                    # seguir en vivo (como tail -f)
journalctl --since "1 hour ago"  # ventana de tiempo
journalctl --since "2026-11-14 22:00" --until "2026-11-14 23:00"
journalctl --list-boots          # listar arranques guardados
```

> Si `journalctl -b -1` no muestra nada, el diario puede no ser persistente.
> Para activarlo: `sudo mkdir -p /var/log/journal` y reiniciar.

### Otras fuentes

```bash
dmesg -T                         # mensajes del kernel con hora legible (hardware, drivers)
systemctl --failed               # servicios del sistema que fallaron
systemctl --user --failed        # lo mismo para tu usuario
systemd-analyze blame            # qué tarda más en el arranque
systemd-analyze critical-chain   # cadena crítica del arranque
```

Los logs de aplicaciones concretas suelen estar en `/var/log/` o en
`~/.local/share/`, `~/.cache/`, `~/.xsession-errors`.

---

## 2. Leer el error con atención

Antes de buscar nada, descompón el mensaje:

- **Quién lo emite** (el nombre antes de los dos puntos: `pipewire`, `kernel`, `systemd`...)
- **Qué intentaba hacer** (abrir, leer, escribir, conectar, cargar)
- **Sobre qué** (un archivo, un dispositivo, un puerto, una librería)
- **Por qué falló** (el texto final)

### Errores típicos y qué significan

| Mensaje | Significado habitual | Por dónde empezar |
|---|---|---|
| `Device or resource busy` (EBUSY) | Otro proceso ya lo usa | `fuser`, `lsof` |
| `No such file or directory` (ENOENT) | Falta un archivo, ruta mal puesta o paquete sin instalar | `dpkg -S`, `ls`, `which` |
| `Permission denied` (EACCES) | Permisos o grupos incorrectos | `ls -l`, `id`, `groups` |
| `Address already in use` | Otro programa ya ocupa ese puerto | `ss -tulpn` |
| `Connection refused` | El servicio no escucha o no está arrancado | `systemctl status`, `ss -tulpn` |
| `cannot open shared object file` | Falta una librería | `ldd`, `apt-file search` |
| `Failed to start ...` | Un servicio falló al arrancar | `systemctl status`, `journalctl -u` |
| `Dependency failed for ...` | Algo de lo que depende falló antes | `systemctl list-dependencies` |
| `No space left on device` | Disco o inodos llenos | `df -h`, `df -i` |
| `Read-only file system` | Disco montado solo lectura (¿errores de disco?) | `dmesg -T`, `mount` |

### Distinguir ruido de problema real

Muchos mensajes son inofensivos (por ejemplo, un módulo opcional que no encuentra
Bluetooth en un equipo sin Bluetooth). Señales de que **sí** importa:

- Se repite constantemente.
- Coincide con un síntoma real (no hay sonido, no arranca el escritorio, va lento).
- Apareció tras un cambio concreto.

Si el sistema funciona y el mensaje es único y de arranque, probablemente puedes
ignorarlo.

---

## 3. Encontrar quién lo causa

### Procesos y recursos ocupados

```bash
fuser -v /ruta/o/dispositivo     # qué procesos usan un archivo o dispositivo
lsof /ruta/o/dispositivo         # lo mismo, con más detalle
lsof -p PID                      # todo lo que tiene abierto un proceso
lsof -i :8080                    # quién usa el puerto 8080
ss -tulpn                        # puertos en escucha y su proceso
```

En `fuser -v`, la columna ACCESS indica cómo lo usa (`F` = abierto, `m` = mapeado
en memoria...). Si un proceso aparece en un recurso que no debería, es sospechoso.

### Identificar el proceso

```bash
ps -p PID -o pid,user,etime,cmd  # qué es y cuánto lleva corriendo
ps aux | grep nombre             # buscar por nombre
pstree -ps PID                   # quién lo lanzó (árbol de procesos)
```

### Saber qué servicio lo lanzó

```bash
systemctl status PID             # systemd te dice a qué unidad pertenece
systemctl status nombre          # estado, últimas líneas de log, ruta del .service
systemctl cat nombre             # ver el archivo .service completo (ExecStart, etc.)
systemctl --user cat nombre      # igual, servicios de usuario
systemd-cgls                     # árbol de todos los servicios y sus procesos
```

### Listar qué se arranca automáticamente

```bash
systemctl list-unit-files --state=enabled          # servicios del sistema
systemctl --user list-unit-files --state=enabled   # servicios de tu usuario
systemctl list-timers                              # tareas programadas
ls ~/.config/autostart/ /etc/xdg/autostart/        # autoarranque del escritorio
```

---

## 4. Aislar: confirmar la hipótesis

Una sospecha no es una causa hasta que la compruebas. Técnicas:

- **Desactivar y observar**
  ```bash
  systemctl --user stop nombre       # parar temporalmente
  systemctl --user disable --now nombre
  ```
  Si el problema desaparece, está confirmado.

- **Reproducirlo a mano.** Ejecuta el programa en una terminal (no como servicio)
  para ver su salida directa.

- **Probar con un usuario nuevo.** Si con otro usuario funciona, el problema está
  en tu configuración personal (`~/.config`, `~/.local`), no en el sistema.
  ```bash
  sudo adduser prueba
  ```

- **Probar con el kernel anterior** desde el menú de GRUB (Opciones avanzadas), si
  sospechas de un cambio de kernel o de drivers.

- **Bisecar**: si hay muchas cosas sospechosas, desactiva la mitad, comprueba, y
  repite sobre la mitad que falla.

- **Un solo cambio a la vez**, y anotar qué hiciste.

---

## 5. Averiguar cuándo empezó: la línea temporal

### Historial de paquetes (Debian/Ubuntu)

```bash
# Qué pasó con un paquete, con fecha y hora exactas
grep -i nombre /var/log/dpkg.log

# Qué comandos de apt se ejecutaron, quién y qué instalaron/quitaron
less /var/log/apt/history.log

# Logs antiguos (rotados y comprimidos)
zgrep -i nombre /var/log/dpkg.log.*.gz
zgrep -i nombre /var/log/apt/history.log.*.gz

# Todo lo instalado/actualizado en los últimos días
grep -E " install | upgrade " /var/log/dpkg.log | tail -50
```

### Cómo leer `dpkg.log`

```
2026-11-14 22:40:50 install fluidsynth:amd64 <none> 2.4.4-1
                    ^^^^^^^ ^^^^^^^^^^^^^^^^ ^^^^^^ ^^^^^^^
                    acción  paquete          versión versión
                                             anterior nueva
```

- `install` con `<none>`: instalación nueva (no era una actualización).
- `upgrade`: de versión X a versión Y.
- `remove` / `purge`: desinstalación.
- `configure`: se aplica la configuración (aquí suelen activarse servicios).

### Cómo leer `apt/history.log`

```
Commandline: apt install lutris wine64 ...      <-- lo que TÚ escribiste
Requested-By: usuario (1000)
Install: paqueteA (1.0), paqueteB (2.0, automatic), ...
Remove:  paqueteC (3.0)
Upgrade: paqueteD (4.0, 4.1)
```

- Lo marcado **`automatic`** no lo pediste: llegó como dependencia.
- **Mira siempre la línea `Remove:`.** Una instalación puede eliminar paquetes que
  usabas sin que lo notes.

### Otras formas de saber qué cambió

```bash
# Archivos modificados recientemente
sudo find /etc -mtime -2 -type f              # en /etc, últimos 2 días
find ~/.config -mtime -2 -type f              # en tu configuración

# Fecha de modificación de un archivo concreto
stat /ruta/archivo

# Comparar con un arranque anterior que sí funcionaba
journalctl -b -1 -p err
journalctl -b 0 -p err
```

---

## 6. Averiguar por qué: el origen de un paquete

### De archivo a paquete y viceversa

```bash
dpkg -S /ruta/archivo        # ¿qué paquete instaló este archivo?
dpkg -L paquete              # ¿qué archivos instaló este paquete?
which programa               # ¿dónde está este ejecutable?
apt-file search nombre.so    # ¿qué paquete (no instalado) tiene este archivo?
                             # (requiere: sudo apt install apt-file && sudo apt-file update)
```

### Dependencias

```bash
apt-cache depends paquete                  # de qué depende
apt-cache rdepends paquete                 # quién depende de él
apt-cache rdepends --installed paquete     # quién, entre lo instalado
apt-cache show paquete | grep -iE "^(depends|recommends|suggests)"
apt-cache policy paquete                   # versiones disponibles y repositorio
apt-mark showauto | grep nombre            # ¿está marcado como automático?
apt-mark showmanual                        # lo que instalaste a propósito
aptitude why paquete                       # explica por qué está instalado (requiere aptitude)
```

### Tipos de relación entre paquetes (Debian/Ubuntu)

| Relación | Qué significa | ¿apt lo instala? |
|---|---|---|
| **Depends** | Imprescindible | Siempre |
| **Recommends** | Muy recomendable | **Sí, por defecto** |
| **Suggests** | Opcional | No |

Esta diferencia explica muchos "¿por qué se instaló esto?": los **Recommends**
entran solos. Para evitarlo en una instalación concreta:

```bash
sudo apt install --no-install-recommends paquete
```

(Úsalo con cuidado: a veces los recomendados son realmente útiles.)

### Simular antes de actuar

```bash
sudo apt install -s paquete       # -s = simular: muestra qué instalaría/quitaría
sudo apt remove -s paquete        # lo mismo para eliminar
```

**Revisa siempre la lista antes de confirmar**, sobre todo la parte de "se
eliminarán".

---

## 7. Corregir de forma duradera

### Si es un servicio no deseado

```bash
systemctl disable --now servicio        # parar y no arrancar al inicio
systemctl mask servicio                 # bloquearlo por completo (ni a mano ni por dependencia)
systemctl unmask servicio               # deshacer el bloqueo
```

(En servicios de tu usuario, añade `--user`.)

`disable` puede revertirse si un paquete se actualiza; `mask` es más firme.

### Si el servicio es útil pero está mal configurado

No edites el archivo original (se sobrescribe al actualizar). Usa un *override*:

```bash
sudo systemctl edit servicio            # crea una sobrescritura en /etc/systemd/system/
systemctl --user edit servicio          # equivalente para servicios de usuario
```

### Si es un paquete que no necesitas

```bash
sudo apt remove paquete                 # quita el paquete, conserva su configuración
sudo apt purge paquete                  # quita también la configuración
sudo apt autoremove                     # quita dependencias huérfanas
```

### Comprobar que se arregló

- Reiniciar y revisar `journalctl -b -p err`.
- Confirmar que el síntoma original desapareció.
- Anotar qué hiciste (para ti dentro de seis meses).

---

## 8. Prevención

- **Leer qué va a instalar `apt` antes de pulsar Enter**, especialmente `Remove`.
- **Simular (`-s`)** en operaciones grandes.
- **Mirar el historial** (`/var/log/apt/history.log`) cuando algo cambia de golpe.
- **Mantener copias** de configuraciones importantes (`~/.config`, `/etc`).
- **Tener `/home` en partición separada** o copias de seguridad, para poder
  reinstalar sin perder datos.
- **Snapshots** (Btrfs + Timeshift/Snapper) si quieres poder volver atrás.
- **Cambiar una cosa a la vez**, para saber cuál causó cada efecto.

---

## 9. Equivalentes en otras distros

### Arch Linux (pacman)

| Objetivo | Comando |
|---|---|
| Historial de instalaciones y actualizaciones | `/var/log/pacman.log` |
| ¿Qué paquete instaló este archivo? | `pacman -Qo /ruta/archivo` |
| Archivos de un paquete | `pacman -Ql paquete` |
| Info y dependencias de un paquete | `pacman -Qi paquete` |
| ¿Quién depende de él? | `pactree -r paquete` |
| Paquetes instalados explícitamente | `pacman -Qe` |
| Paquetes instalados como dependencia | `pacman -Qd` |
| Huérfanos | `pacman -Qdt` |

En Arch las dependencias opcionales solo se *listan*, no se instalan solas, y los
servicios no se activan automáticamente al instalar un paquete.

### Fedora / RHEL (dnf)

| Objetivo | Comando |
|---|---|
| Historial de transacciones | `dnf history` |
| Detalle de una transacción | `dnf history info N` |
| Deshacer una transacción | `dnf history undo N` |
| ¿Qué paquete instaló este archivo? | `rpm -qf /ruta/archivo` |
| Archivos de un paquete | `rpm -ql paquete` |
| ¿Quién depende de él? | `dnf repoquery --whatrequires paquete` |
| De qué depende | `dnf repoquery --requires paquete` |

---

## 10. Chuleta de método

1. **Leer** el error y descomponerlo (quién, qué, sobre qué, por qué).
2. **Logs**: `journalctl -b -p err`, `dmesg -T`, `systemctl --failed`.
3. **Localizar al culpable**: `fuser`/`lsof`/`ss`, `ps`, `systemctl status`.
4. **Confirmar**: parar o desactivar y ver si el problema desaparece.
5. **Línea temporal**: `/var/log/dpkg.log` y `/var/log/apt/history.log`.
6. **Origen**: `dpkg -S`, `apt-cache rdepends`, `apt-mark showauto`.
7. **Corregir**: `disable` / `mask` / `systemctl edit` / `apt remove`.
8. **Verificar** y **anotar** lo que hiciste.

---

## Apéndice: el caso resuelto, en una línea por paso

| Paso | Qué se hizo | Qué se descubrió |
|---|---|---|
| Leer el error | `Device or resource busy` en PipeWire | Otro proceso ocupa la tarjeta de sonido |
| Localizar | `fuser -v /dev/snd/*` | `fluidsynth` tenía `pcmC0D0p` abierto |
| Descartar | `pactl info`, `systemctl --user status` | No había PulseAudio duplicado |
| Confirmar | `systemctl --user disable --now fluidsynth` | El error desapareció |
| Línea temporal | `dpkg.log` | Instalado el día anterior (`<none>` → no era actualización) |
| Origen | `apt/history.log` | Entró como `automatic` al instalar Lutris + Wine |
| Por qué | Recommends de apt | Wine recomienda soporte MIDI |
| Corrección | `apt remove` o `mask` | No vuelve a ocurrir |

---

*Leer con:* `glow diagnostico-linux-general.md`

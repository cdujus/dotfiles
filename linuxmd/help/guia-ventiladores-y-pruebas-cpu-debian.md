# Guía: control y monitoreo de ventiladores en Debian 13 (KDE)

Configuración probada en: **MSI H110M PRO-VH**, chip **Nuvoton NCT6793D**, CPU Intel de 4 núcleos.
Resultado: ventilador `fan2` controlado por `pwm2`, con curva según la temperatura de la CPU.

---

## 1. Instalar herramientas

```bash
sudo apt install lm-sensors fancontrol
```

## 2. Detectar sensores

```bash
sudo sensors-detect
```

- Responde **YES** a las preguntas por defecto.
- Al final, si pregunta *"Do you want to add these lines automatically to /etc/modules?"*, responde **YES**.
- Ignora el mensaje `/etc/init.d/kmod start` (es de SysV; en systemd no existe).

Módulos detectados en esta placa:

```
coretemp
nct6775
```

### Cargarlos de forma permanente (forma moderna)

`/etc/modules` está obsoleto. Usa:

```bash
printf "coretemp\nnct6775\n" | sudo tee /etc/modules-load.d/sensors.conf
```

Cargarlos ahora sin reiniciar:

```bash
sudo modprobe coretemp
sudo modprobe nct6775
lsmod | grep -E "coretemp|nct6775"
```

## 3. Ver velocidad y temperatura

```bash
sensors
```

Monitor en vivo (útil para esta guía):

```bash
watch -n 2 'sensors | grep -E "fan|pwm|Package"'
```

### Interpretar la salida

- **Temperatura real de la CPU:** `Package id 0` y `Core N` (módulo `coretemp`).
- **Ignorar** valores absurdos como `SYSTIN +112°C`, `CPUTIN +127.5°C`, `TSI* +3892314°C`: son entradas sin sensor conectado.
- Las `ALARM` de voltaje (`in*`) son normales con este driver.
- `fanN: 0 RPM` = no hay ventilador conectado a ese conector.
- Aquí solo `fan2` gira (el resto marca 0).

### Widget en KDE

Clic derecho en el escritorio → *Añadir widgets* → **System Monitor Sensors** → elegir los sensores de ventilador y temperatura.

---

## 4. Identificar el número de hwmon

Los números `hwmonN` pueden cambiar entre arranques o actualizaciones.

```bash
for h in /sys/class/hwmon/hwmon*; do echo $h: $(cat $h/name); done
```

Resultado en este equipo:

```
hwmon0: acpitz
hwmon1: pch_skylake
hwmon2: coretemp
hwmon3: nct6793
```

Comprobar las rutas de dispositivo (se usan en `/etc/fancontrol`):

```bash
readlink -f /sys/class/hwmon/hwmon2/device   # /sys/devices/platform/coretemp.0
readlink -f /sys/class/hwmon/hwmon3/device   # /sys/devices/platform/nct6775.2592
```

---

## 5. Probar el control manual

Averigua qué `pwm` mueve qué ventilador. **Escribe el número real (hwmon3), no `hwmonX`.**

```bash
cd /sys/class/hwmon/hwmon3
echo 1 | sudo tee pwm2_enable      # 1 = manual
echo 255 | sudo tee pwm2           # máxima
sleep 4; cat fan2_input            # ~1760 RPM
echo 100 | sudo tee pwm2
sleep 4; cat fan2_input            # ~650 RPM
```

Valores PWM: 0 (parado) a 255 (máxima). Los cambios manuales se pierden al reiniciar.

Devolver al control automático de la BIOS:

```bash
echo 5 | sudo tee /sys/class/hwmon/hwmon3/pwm2_enable
```

> **Aviso:** si `cd` falla, los `tee` crean archivos sueltos `pwm2` y `pwm2_enable` en el directorio actual. Bórralos con `rm pwm2 pwm2_enable`.

---

## 6. Configurar fancontrol

### Nota importante sobre `pwmconfig`

En esta placa `pwmconfig` dice **"Manual control mode not supported, skipping"** y no genera configuración útil. Se escribe `/etc/fancontrol` **a mano**.

### Crear /etc/fancontrol

```bash
sudo tee /etc/fancontrol <<'EOF'
INTERVAL=10
DEVPATH=hwmon2=devices/platform/coretemp.0 hwmon3=devices/platform/nct6775.2592
DEVNAME=hwmon2=coretemp hwmon3=nct6793
FCTEMPS=hwmon3/pwm2=hwmon2/temp1_input
FCFANS=hwmon3/pwm2=hwmon3/fan2_input
MINTEMP=hwmon3/pwm2=35
MAXTEMP=hwmon3/pwm2=70
MINSTART=hwmon3/pwm2=100
MINSTOP=hwmon3/pwm2=60
MINPWM=hwmon3/pwm2=60
MAXPWM=hwmon3/pwm2=255
EOF
```

### Qué significa cada parámetro

| Parámetro | Significado |
|-----------|-------------|
| `INTERVAL` | Cada cuántos segundos se recalcula la velocidad |
| `FCTEMPS` | Qué temperatura gobierna qué ventilador (`temp1_input` de coretemp = Package id 0) |
| `FCFANS` | Qué lectura de RPM corresponde a cada PWM |
| `MINTEMP` | Por debajo de esta temperatura (°C), el ventilador va al mínimo |
| `MAXTEMP` | A esta temperatura o más, va al máximo |
| `MINSTART` | PWM necesario para arrancar el ventilador parado |
| `MINSTOP` | PWM por debajo del cual el ventilador se para |
| `MINPWM` / `MAXPWM` | Límites inferior y superior del PWM |

**Regla obligatoria:** `MINPWM <= MINSTOP <= MINSTART`. Si no se cumple, el servicio falla con:

```
For normal drive MINSTOP must be greater than or equal to MINPWM
```

### Activar el servicio

```bash
sudo systemctl enable --now fancontrol
systemctl status fancontrol
```

Debe mostrar `active (running)`.

---

## 7. Verificar que regula

```bash
watch -n 2 'sensors | grep -E "fan2|pwm2|Package"'
```

- `pwm2 ... MANUAL CONTROL` es lo **esperado**: fancontrol pone el canal en manual para escribirlo él.
- En reposo (~33-36 °C): ~600 RPM, PWM ~41 %.

### Prueba de carga

```bash
yes > /dev/null      # una instancia por núcleo (4 en esta CPU), en terminales separadas
```

Cierra con `Ctrl+C`. Alternativa controlada:

```bash
sudo apt install stress-ng
stress-ng --cpu 4 --timeout 60s
```

Resultado de referencia: carga ~90 %, temperatura estable en **51 °C**, ventilador a **~1083 RPM**. Excelente margen (límite `high` = 84 °C, `crit` = 100 °C).

---

## 8. Ajustes habituales

Tras editar `/etc/fancontrol`, aplica siempre con:

```bash
sudo systemctl restart fancontrol
```

- **Más silencio:** subir `MINTEMP` (40) y `MAXTEMP` (75), o bajar `MINPWM` y `MINSTOP` (por ejemplo 45 y 45, manteniendo `MINSTOP >= MINPWM`).
- **Más refrigeración:** bajar `MINTEMP` (30) y `MAXTEMP` (60), o subir `MINPWM`.

---

## 9. Solución de problemas

Ver el log:

```bash
sudo journalctl -u fancontrol -e --no-pager | tail -30
```

| Síntoma | Causa y solución |
|---------|------------------|
| `MINSTOP must be greater than or equal to MINPWM` | Corregir valores en `/etc/fancontrol` |
| `Start request repeated too quickly` | `sudo systemctl reset-failed fancontrol` y luego `restart` |
| `Device path of hwmonN has changed` / error de DEVPATH | Cambió el número hwmon. Repetir sección 4 y ajustar `DEVPATH`, `DEVNAME` y las líneas `hwmonN/...` |
| `sensors` no muestra ventiladores | Comprobar `lsmod`; probar `sudo modprobe nct6775`. Si da `Device or resource busy`, añadir `acpi_enforce_resources=lax` a `GRUB_CMDLINE_LINUX_DEFAULT` en `/etc/default/grub`, luego `sudo update-grub` y reiniciar |
| Ventilador atascado a velocidad máxima/mínima tras pruebas | `echo 5 \| sudo tee /sys/class/hwmon/hwmon3/pwm2_enable` (automático BIOS) y reiniciar fancontrol |
| Módulo `it87` no carga (otras placas ITE) | Driver externo: https://github.com/frankcrawford/it87 (`sudo make dkms`) |

### Desactivar fancontrol y volver a la BIOS

```bash
sudo systemctl disable --now fancontrol
echo 5 | sudo tee /sys/class/hwmon/hwmon3/pwm2_enable
```

### Alternativa sin software

BIOS (tecla **Supr**) → *Hardware Monitor* → *Smart Fan*: curva persistente e independiente del sistema operativo.

---

## 10. Pruebas de frecuencia de la CPU (i7-6700)

El i7-6700 no es "K": no se puede overclockear. Su turbo depende de cuántos núcleos están activos:

| Núcleos activos | Frecuencia máxima |
|---|---|
| 1 | 4,0 GHz |
| 2 | 3,9 GHz |
| 3 | 3,8 GHz |
| 4 | 3,7 GHz |

Base: 3,4 GHz. Mínima en reposo: 800 MHz.

### Ver la frecuencia en tiempo real

```bash
watch -n 1 "grep MHz /proc/cpuinfo"
```

### Información y límites configurados

```bash
lscpu | grep -i mhz
sudo apt install linux-cpupower
cpupower frequency-info
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_driver     # intel_pstate
cat /sys/devices/system/cpu/cpu0/cpufreq/scaling_governor   # powersave es normal
cat /sys/devices/system/cpu/intel_pstate/no_turbo           # 0 = turbo activado
```

### Prueba de reposo

Con el sistema tranquilo, todos los hilos deben bajar a ~800 MHz. Si es así, EIST y los C-States funcionan.

### Prueba de turbo con un solo núcleo

Antes de empezar, comprueba que no queden instancias antiguas:

```bash
pgrep -c yes        # debe dar 0 antes de empezar
pkill yes           # si da más de 0
```

Lanza una sola instancia y observa:

```bash
yes > /dev/null
```

Esperado: un hilo cerca de **3900-4000 MHz**. El planificador mueve el proceso entre núcleos, y `/proc/cpuinfo` es una lectura puntual, así que puede haber varios hilos altos a la vez mientras se enfrían. No es un fallo.

### Prueba de turbo con todos los núcleos

Una instancia de `yes` por hilo (8 en este equipo), o:

```bash
stress-ng --cpu 8 --timeout 60s
```

Esperado: todos los hilos a **3700 MHz** (turbo con 4 núcleos activos).

### Medida más fiable: turbostat

```bash
sudo turbostat --interval 2
```

Columnas útiles: `Bzy_MHz` (frecuencia real mientras trabaja), `Busy%`, temperatura y `PkgWatt`.

### Resultados de referencia en este equipo

| Prueba | Resultado | Conclusión |
|---|---|---|
| Reposo | 800 MHz en todos los hilos | EIST y C-States funcionan |
| 1 núcleo cargado | hasta ~3996 MHz | Turbo máximo (4,0 GHz) |
| Todos los núcleos cargados | 3700 MHz | Turbo con 4 núcleos, según especificación |
| `no_turbo` | 0 | Turbo activado |

Temperatura a plena carga: ~51 °C, con el ventilador a ~1083 RPM. Sin throttling.

### Si no llega a la frecuencia máxima

- **Turbo desactivado:** `no_turbo` = 1. Activar *Intel Turbo Boost* en la BIOS.
- **Governor:** forzar rendimiento con `sudo cpupower frequency-set -g performance`.
- **Perfil de energía de KDE** en modo ahorro: cambiarlo a equilibrado o rendimiento.
- **Frecuencia fija en reposo** (no baja de ~3700 MHz): revisar en la BIOS que *Intel SpeedStep (EIST)* y los *C-States* estén activados.
- **Limitación térmica o de potencia:** los valores bajarían y fluctuarían bajo carga; con estas temperaturas no ocurre.

### Schedulers

- **CPU:** el kernel 6.12 de Debian 13 usa EEVDF, adecuado para escritorio. Las alternativas (sched_ext con `scx_*`, kernels XanMod o CachyOS con BORE) solo merecen la pena si hay tirones concretos bajo carga. Comprobar soporte: `zgrep SCHED_CLASS_EXT /boot/config-$(uname -r)`.
- **E/S (disco):** `cat /sys/block/sda/queue/scheduler`. Recomendado: `none` o `mq-deadline` en SSD/NVMe; `bfq` o `mq-deadline` en HDD.

---

## 11. Resumen rápido (si ya sabes lo que haces)

```bash
sudo apt install lm-sensors fancontrol
sudo sensors-detect
printf "coretemp\nnct6775\n" | sudo tee /etc/modules-load.d/sensors.conf
for h in /sys/class/hwmon/hwmon*; do echo $h: $(cat $h/name); done
# probar pwm manualmente (sección 5), luego crear /etc/fancontrol (sección 6)
sudo systemctl enable --now fancontrol
watch -n 2 'sensors | grep -E "fan|pwm|Package"'
watch -n 1 "grep MHz /proc/cpuinfo"       # frecuencia de la CPU
```

Leer esta guía con: `glow guia-ventiladores-debian.md`

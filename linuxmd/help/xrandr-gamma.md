# Configurar gamma por monitor con xrandr

Guía rápida para ajustar el gamma de un monitor específico en **X11** usando `xrandr`.

---

## 1. Identificar el monitor

```bash
xrandr --query
```

Busca las líneas que terminan en `connected`. El nombre al inicio de la línea es el que necesitas:

```text
HDMI-1 connected 1920x1080+0+0 ...
DP-1 connected 2560x1440+1920+0 ...
eDP-1 connected primary 1920x1080+0+0 ...
```

Para listar solo los monitores conectados:

```bash
xrandr --query | grep " connected"
```

---

## 2. Aplicar el gamma

Sintaxis:

```bash
xrandr --output <MONITOR> --gamma R:G:B
```

Los tres valores corresponden a **rojo : verde : azul**. El valor neutro es `1.0:1.0:1.0`.

### Ejemplos

| Efecto                         | Comando                                          |
| ------------------------------ | ------------------------------------------------ |
| Valores por defecto            | `xrandr --output HDMI-1 --gamma 1.0:1.0:1.0`     |
| Más brillo en tonos medios     | `xrandr --output HDMI-1 --gamma 1.2:1.2:1.2`     |
| Más oscuro en tonos medios     | `xrandr --output HDMI-1 --gamma 0.8:0.8:0.8`     |
| Luz cálida (menos azul)        | `xrandr --output HDMI-1 --gamma 1.0:0.9:0.7`     |
| Luz muy cálida (modo nocturno) | `xrandr --output HDMI-1 --gamma 1.0:0.8:0.6`     |

> **Tip:** cambia los valores poco a poco (de 0.1 en 0.1) para encontrar el punto que te resulte cómodo.

---

## 3. Varios monitores

Puedes configurar cada uno con valores distintos en una sola llamada:

```bash
xrandr \
  --output HDMI-1 --gamma 1.0:0.9:0.8 \
  --output DP-1   --gamma 1.0:1.0:1.0
```

---

## 4. Hacerlo permanente

El gamma de `xrandr` **se pierde al reiniciar o cerrar sesión**. Para aplicarlo automáticamente:

### Opción A: `~/.xprofile` o `~/.xinitrc`

```bash
# ~/.xprofile
xrandr --output HDMI-1 --gamma 1.0:0.9:0.8
```

### Opción B: aplicaciones al inicio

Añade el comando como entrada de autoarranque en tu entorno de escritorio (GNOME, KDE, XFCE, etc.).

### Opción C: script reutilizable

```bash
#!/bin/bash
# ~/bin/gamma.sh
MONITOR="HDMI-1"
GAMMA="${1:-1.0:1.0:1.0}"

xrandr --output "$MONITOR" --gamma "$GAMMA"
```

Uso:

```bash
chmod +x ~/bin/gamma.sh
~/bin/gamma.sh 1.0:0.9:0.8   # aplicar
~/bin/gamma.sh               # restablecer
```

---

## 5. Notas importantes

- **Solo X11.** En Wayland `xrandr` no controla el gamma. Alternativas:
  - `gammastep`
  - `wlsunset`
  - Ajustes de color/noche de tu compositor (GNOME, KDE...)
- `--brightness` es un ajuste **por software**: no modifica la retroiluminación real del monitor.
- Si algún valor no tiene efecto, comprueba que el nombre del monitor sea exacto (distingue mayúsculas y guiones).
- Para volver a la normalidad en cualquier momento:

```bash
xrandr --output HDMI-1 --gamma 1.0:1.0:1.0
```

---

## Resumen rápido

```bash
xrandr --query | grep " connected"                 # ver monitores
xrandr --output HDMI-1 --gamma 1.0:0.9:0.8         # aplicar
xrandr --output HDMI-1 --gamma 1.0:1.0:1.0         # restablecer
```

---

*Para leerlo en terminal:* `glow xrandr-gamma.md`

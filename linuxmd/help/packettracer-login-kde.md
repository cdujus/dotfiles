# Packet Tracer en KDE: el login no abre el navegador

Guía de referencia para cuando Packet Tracer no abre el navegador al iniciar sesión.

---

## Solución rápida

Arranca Packet Tracer así desde la terminal:

```bash
XDG_CURRENT_DESKTOP=GNOME packettracer
```

Esta fue la que funcionó.

---

## Hacerlo permanente

Para no escribirlo cada vez:

1. Copia el lanzador a tu carpeta de usuario:

   ```bash
   ls /usr/share/applications | grep -i -E "pt|packet|cisco"
   cp /usr/share/applications/NOMBRE.desktop ~/.local/share/applications/
   ```

2. Edita la copia y cambia la línea `Exec=` añadiendo `env XDG_CURRENT_DESKTOP=GNOME` al principio:

   ```ini
   Exec=env XDG_CURRENT_DESKTOP=GNOME /opt/pt/bin/PacketTracer %f
   ```

   (deja la ruta que ya tenías, solo añade lo de `env ...` delante)

3. Actualiza la base de datos de lanzadores:

   ```bash
   update-desktop-database ~/.local/share/applications/
   ```

---

## Por qué pasa (explicación sencilla)

Imagina esta cadena de eventos:

```
Packet Tracer  →  xdg-open  →  herramienta para abrir el navegador  →  navegador
```

1. Cuando pulsas "Login", Packet Tracer no abre el navegador él mismo. Le pide a un programa del sistema llamado **`xdg-open`** que lo haga.
2. `xdg-open` mira en qué escritorio estás (variable `XDG_CURRENT_DESKTOP`) y elige la herramienta adecuada.
3. **En KDE** elige una herramienta de KDE (`kde-open`, `kioclient`...). Esas herramientas están hechas con **Qt**.
4. Packet Tracer trae **su propia versión antigua de Qt** y le dice al sistema "usa mis librerías" mediante la variable `LD_LIBRARY_PATH`. Esa instrucción la heredan todos los programas que lance, incluida la herramienta de KDE.
5. La herramienta de KDE intenta cargar el Qt viejo de Packet Tracer en vez del suyo, las versiones no encajan y **falla en silencio**: no ves ningún error, simplemente no pasa nada.

### Por qué lo arregla poner GNOME

Si le dices a `xdg-open` que estás en GNOME, usa otra herramienta (`gio open`), que está hecha con **GLib** y no con Qt. Como no usa Qt, las librerías viejas de Packet Tracer no le afectan y el navegador se abre.

Es solo un "engaño" temporal para ese programa. No cambia nada en tu KDE ni en el resto del sistema.

> Nota: esta es la explicación más probable según cómo funciona `xdg-open`. No se ha verificado con `strace`, pero encaja con que el cambio lo arregle al instante.

---

## Si no funciona: otras opciones

| Intento | Comando |
|---|---|
| Otra forma de forzar el modo genérico | `DE=generic packettracer` |
| Indicar el navegador a mano | `BROWSER=firefox packettracer` |
| Probar el X11 de Qt (si falla en Wayland) | `QT_QPA_PLATFORM=xcb packettracer` |

Se pueden combinar:

```bash
XDG_CURRENT_DESKTOP=GNOME BROWSER=firefox packettracer
```

---

## Si el navegador abre pero no vuelve a Packet Tracer

Entonces falla el manejador del esquema `pktracer://`, que es otro problema distinto.

Comprueba si está registrado:

```bash
xdg-mime query default x-scheme-handler/pktracer
```

Si sale vacío, regístralo con el nombre real de tu `.desktop`:

```bash
xdg-mime default NOMBRE.desktop x-scheme-handler/pktracer
```

---

## Diagnóstico general

Para comprobar si el problema es `xdg-open` y no Packet Tracer:

```bash
# ¿Se abre el navegador desde la terminal normal?
xdg-open https://www.netacad.com

# ¿Y simulando el entorno de Packet Tracer?
LD_LIBRARY_PATH=/opt/pt/bin xdg-open https://www.netacad.com
```

Si el primero funciona y el segundo falla, es el conflicto de librerías Qt descrito arriba (ajusta la ruta `/opt/pt/bin` a donde esté instalado en tu sistema).

---

## Resumen

| Dato | Valor |
|---|---|
| Síntoma | Login no abre el navegador, sin error |
| Causa probable | Conflicto de librerías Qt entre Packet Tracer y las herramientas de KDE |
| Solución | `XDG_CURRENT_DESKTOP=GNOME packettracer` |
| Permanente | Editar `Exec=` del `.desktop` en `~/.local/share/applications/` |

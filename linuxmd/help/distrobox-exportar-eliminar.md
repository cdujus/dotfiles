# Distrobox: exportar y eliminar programas

`distrobox-export` se ejecuta **dentro del contenedor** y crea en el host un wrapper (binarios) o un lanzador `.desktop` (aplicaciones gráficas) que arrancan el programa dentro del contenedor.

> `$HOME` está compartido entre host y contenedor. Esto es lo que hace que todo funcione, pero también la causa de los conflictos de nombres (ver sección "Conflictos").

---

## 1. Exportar

Entra primero al contenedor:

```
distrobox enter nombre-contenedor
```

### Binario (CLI)

```
distrobox-export --bin /usr/bin/yt-dlp --export-path ~/.local/bin
```

- Crea un wrapper en `~/.local/bin/yt-dlp` en el host.
- Asegúrate de que `~/.local/bin` esté en tu `$PATH`.
- Usa la ruta completa del binario real (`which yt-dlp` dentro del contenedor).

Opciones útiles:

```
--extra-flags "..."   # flags extra que se pasan al programa al ejecutarlo
--sudo                # ejecuta el binario con sudo dentro del contenedor
```

### Aplicación gráfica

```
distrobox-export --app nombre-app
```

- Crea un lanzador `.desktop` en `~/.local/share/applications/`.
- Aparece en el menú de aplicaciones (puede requerir cerrar sesión o refrescar el menú).

Opción útil:

```
--export-label "texto"   # etiqueta que se añade al nombre en el menú (para distinguirla)
```

### Ejecutar sin exportar

```
distrobox enter nombre-contenedor -- comando --args
```

### Lo contrario: ejecutar un comando del host desde el contenedor

```
distrobox-host-exec comando
```

---

## 2. Conflictos de nombre (importante)

Si el binario real **ya está en `~/.local/bin`** y exportas a `~/.local/bin`, el wrapper chocaría con el binario real (mismo nombre, misma carpeta).

`--bin` **no tiene opción de prefijo o sufijo** para renombrar el wrapper. Soluciones:

**A. Mover el binario real y exportar encima (la más limpia)**

```
mkdir -p ~/.local/share/yt-dlp-real
mv ~/.local/bin/yt-dlp ~/.local/share/yt-dlp-real/yt-dlp
distrobox-export --bin ~/.local/share/yt-dlp-real/yt-dlp --export-path ~/.local/bin
```

**B. Exportar a otra carpeta y darle prioridad en el PATH**

```
mkdir -p ~/.local/distrobox-bin
distrobox-export --bin ~/.local/bin/yt-dlp --export-path ~/.local/distrobox-bin
export PATH="$HOME/.local/distrobox-bin:$PATH"
```

**C. Wrapper manual con otro nombre** (`~/.local/bin/yt-dlp-box`)

```
#!/bin/sh
exec distrobox enter nombre-contenedor -- ~/.local/bin/yt-dlp "$@"
```

```
chmod +x ~/.local/bin/yt-dlp-box
```

**D. Instalar el binario fuera del home** (por ejemplo `/usr/local/bin` dentro del contenedor) y exportarlo a `~/.local/bin` sin conflicto.

---

## 3. Listar lo que está exportado

Dentro del contenedor, si tu versión lo soporta:

```
distrobox-export --list-binaries
distrobox-export --list-apps
distrobox-export --help      # para ver qué soporta tu versión
```

Desde el host, buscando los archivos creados:

```
# Wrappers de binarios (llevan un marcador identificable)
grep -l "distrobox_binary" ~/.local/bin/* 2>/dev/null

# Lanzadores de aplicaciones
grep -l "distrobox" ~/.local/share/applications/*.desktop 2>/dev/null
```

---

## 4. Eliminar una exportación

### Forma limpia (desde dentro del contenedor)

Repite el comando de exportación añadiendo `--delete`:

```
distrobox enter nombre-contenedor

# Binario
distrobox-export --bin /usr/bin/yt-dlp --export-path ~/.local/bin --delete

# Aplicación
distrobox-export --app nombre-app --delete
```

### Forma manual (desde el host)

Útil si el contenedor ya no existe o el comando falla. Localiza primero con los `grep` de la sección 3 y revisa la lista antes de borrar:

```
rm ~/.local/bin/nombre
rm ~/.local/share/applications/nombre*.desktop
update-desktop-database ~/.local/share/applications
```

Si el icono sigue en el menú, cierra sesión y vuelve a entrar.

### Si moviste el binario real (opción A del apartado 2)

Eliminar el wrapper **no restaura** el binario original. Está en la carpeta a la que lo moviste. Para recuperarlo:

```
mv ~/.local/share/yt-dlp-real/yt-dlp ~/.local/bin/yt-dlp
```

O bórralo también si ya no lo quieres.

---

## 5. Qué NO se borra al quitar la exportación

Quitar la exportación solo elimina el wrapper o el lanzador **del host**. Sigue existiendo:

- El programa instalado dentro del contenedor.
- Su configuración, datos y caché (en `~/.config/`, `~/.local/share/`, `~/.cache/`, que son tu home compartido).

Para desinstalar del todo:

```
# Dentro del contenedor (o con distrobox enter -- ...)
sudo apt remove paquete        # Debian/Ubuntu
sudo dnf remove paquete        # Fedora
sudo pacman -R paquete         # Arch
```

Y para encontrar la configuración sobrante:

```
ls -d ~/.config/nombre* ~/.local/share/nombre* ~/.cache/nombre* ~/.local/state/nombre* 2>/dev/null
```

Revisa la lista antes de borrar nada, sobre todo con nombres genéricos.

---

## 6. Eliminar el contenedor entero

```
distrobox list                      # ver contenedores
distrobox stop nombre-contenedor
distrobox rm nombre-contenedor
```

**Antes**, comprueba que no queden exportaciones apuntando a él (se quedarían rotas):

```
grep -l "distrobox_binary" ~/.local/bin/* 2>/dev/null
grep -l "distrobox" ~/.local/share/applications/*.desktop 2>/dev/null
```

Borrar el contenedor **no** borra tu `$HOME`, pero sí todo lo instalado dentro de él fuera del home (paquetes, `/usr`, `/etc` del contenedor).

---

## 7. Problemas habituales

| Problema | Causa probable | Solución |
|---|---|---|
| El comando exportado no se encuentra | `~/.local/bin` no está en el `$PATH` | Añadirlo en `~/.bashrc` / `~/.zshrc` |
| El wrapper se llama a sí mismo | Conflicto de nombre con el binario real | Ver sección 2 |
| La primera ejecución tarda | El contenedor estaba apagado y arranca | Normal; las siguientes son rápidas |
| El icono de la app no aparece | Menú sin refrescar | `update-desktop-database ~/.local/share/applications` o reiniciar sesión |
| Wrapper roto tras borrar el contenedor | Apuntaba a un contenedor que ya no existe | Borrar el wrapper a mano |
| `--delete` no encuentra la exportación | Parámetros distintos a los de la exportación | Usar exactamente los mismos `--bin`/`--app` y `--export-path` |

---

## Hábito recomendado

Igual que con `find ... -delete`: antes de borrar, **lista primero** (`grep -l`, `ls`) y comprueba que solo coincide lo que quieres eliminar.

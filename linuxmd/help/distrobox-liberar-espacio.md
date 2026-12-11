# Distrobox + Podman: liberar espacio

Notas para recuperar espacio borrando el contenedor de Arch y sus imágenes.

## Dónde se guarda todo

Con Podman rootless, contenedores e imágenes viven en:

```
~/.local/share/containers/storage/
```

Ruta exacta: `podman info | grep -i graphroot`

## Dónde está el espacio

El contenedor casi no ocupa nada; el peso está en la **imagen**.

| Qué | Tamaño aprox. | Cómo se borra |
|---|---|---|
| Contenedor (solo cambios encima de la imagen) | ~168 kB | `distrobox rm` |
| Imagen `localhost/arch:2026-10-31` (la del clon) | ~6,26 GB | `podman rmi` |
| Imagen base `docker.io/library/archlinux:latest` | ~411 MB | `podman rmi` |

**Importante:** `distrobox rm` solo libera unos kB. Las ~6 GB se recuperan con `podman rmi`, y solo después de borrar el contenedor que usa la imagen.

## Pasos para recuperar el espacio

```bash
distrobox list                            # ver el nombre del contenedor
distrobox stop NOMBRE                     # si está en marcha
distrobox rm NOMBRE                       # añade --force si se queja
podman rmi localhost/arch:2026-10-31      # aquí se liberan los ~6 GB
podman rmi docker.io/library/archlinux:latest   # opcional, ~411 MB
podman system prune                       # limpia restos sin usar
```

Nota: `podman image prune` sin `-a` solo borra imágenes sin etiqueta, así que no elimina las de arriba.

## Qué se pierde y qué no

- **Se pierde:** todo lo instalado con pacman dentro del contenedor (kitty, yazi, ffmpeg, etc.) y los cambios en `/etc`, `/usr`, `/opt`.
- **No se pierde:** tu `$HOME` (`~/.config`, `~/.cache`, `~/.local`, proyectos), porque Distrobox lo comparte con el host.

## Guardar la lista de paquetes antes de borrar

```bash
# Paquetes de repos oficiales
distrobox enter NOMBRE -- pacman -Qqe > ~/paquetes-arch.txt

# Paquetes del AUR (aparte)
distrobox enter NOMBRE -- pacman -Qqem > ~/paquetes-aur.txt
```

Reinstalar en un contenedor nuevo:

```bash
distrobox create --nvidia --name arch --image archlinux:latest
distrobox enter arch
sudo pacman -Syu
sudo pacman -S --needed - < ~/paquetes-arch.txt
```

## Comprobar el espacio recuperado

```bash
podman images
podman system df
du -sh ~/.local/share/containers/storage/
```

El valor de `du` es el espacio real en disco. `podman images` suma tamaños lógicos y las capas compartidas se cuentan varias veces.

## Qué NO ejecutar (salvo que quieras borrar todo)

```bash
podman system prune -a    # borra todas las imágenes sin contenedor activo
podman system reset       # borra TODO el storage de Podman
```

## Mover el storage a otro disco (alternativa a borrar)

Editar `~/.config/containers/storage.conf`:

```toml
[storage]
driver = "overlay"
graphroot = "/ruta/nueva/containers"
```

Los contenedores existentes dejan de aparecer en la nueva ruta, así que habría que recrearlos.

## Comandos útiles

| Comando | Para qué |
|---|---|
| `distrobox list` | Ver contenedores |
| `distrobox enter NOMBRE` | Entrar |
| `distrobox stop NOMBRE` | Detener |
| `distrobox create --clone ORIGEN --name NUEVO` | Clonar (el original debe estar parado) |
| `podman images` | Ver imágenes |
| `podman system df` | Ver uso de espacio |

# 🧹 Espacio en disco en Debian

Guía rápida: **encontrar qué ocupa espacio** (`df`, `du`, herramientas TUI/GUI) y **limpiar caché** de forma segura.

> Léelo con: `glow -p espacio-disco-debian.md`

---

## 1. `df` — Visión general por partición

| Comando | Qué hace |
|---|---|
| `df -h` | Uso por partición en formato legible |
| `df -hT` | Igual, mostrando el tipo de sistema de archivos |
| `df -h -x tmpfs -x devtmpfs` | Oculta sistemas virtuales (menos ruido) |
| `df -h /home` | Solo la partición donde está `/home` |
| `df -i` | Uso de **inodos** (disco "lleno" con espacio libre = faltan inodos) |
| `df -hT --total` | Añade una línea de total |

```bash
# Mi favorito: limpio y claro
df -hT -x tmpfs -x devtmpfs -x squashfs
```

---

## 2. `du` — Qué carpetas/archivos ocupan más

### Lo básico

```bash
du -sh carpeta/            # Tamaño total de una carpeta
du -sh *                   # Tamaño de cada elemento del directorio actual
du -sh * .[!.]* 2>/dev/null | sort -rh | head   # Incluye ocultos, ordenado
```

### Los más útiles (copia y pega)

```bash
# Top 20 carpetas de primer nivel en /  (sin saltar a otras particiones)
sudo du -xh / --max-depth=1 2>/dev/null | sort -rh | head -20

# Top 20 en /var, bajando 2 niveles
sudo du -xh /var --max-depth=2 2>/dev/null | sort -rh | head -20

# Top 20 en tu home
du -h ~ --max-depth=2 2>/dev/null | sort -rh | head -20

# Los 20 archivos individuales más grandes dentro de una ruta
sudo du -ah /var 2>/dev/null | sort -rh | head -20

# Buscar archivos de más de 500 MB en todo el sistema
sudo find / -xdev -type f -size +500M -exec ls -lh {} + 2>/dev/null

# Archivos grandes modificados hace más de 1 año
find ~ -type f -size +100M -mtime +365 -exec ls -lh {} +
```

### Opciones clave de `du`

| Opción | Significado |
|---|---|
| `-h` | Tamaños legibles (K, M, G) |
| `-s` | Solo el total (summary) |
| `-x` | No cruzar a otros sistemas de archivos |
| `-a` | Incluir archivos, no solo carpetas |
| `-c` | Mostrar total al final |
| `--max-depth=N` | Profundidad máxima (`-d N` también vale) |
| `--exclude='*.iso'` | Excluir patrón |
| `--time` | Mostrar fecha de última modificación |
| `--apparent-size` | Tamaño "aparente" en vez de bloques reales (útil con archivos dispersos) |

> 💡 `sort -rh` ordena de mayor a menor entendiendo K/M/G.

---

## 3. Herramientas interactivas (mucho mejores que `du` a pelo)

### En terminal (TUI)

```bash
sudo apt install ncdu duf
```

| Herramienta | Uso | Notas |
|---|---|---|
| **ncdu** | `ncdu /` o `sudo ncdu -x /` | Navegas con flechas, borras con `d`. **La más práctica** |
| **duf** | `duf` | `df` moderno, con colores y tablas |
| **gdu** | `gdu /` | Como ncdu pero más rápido (si está en tu repo: `apt install gdu`) |
| **dust** | `dust -d 2` | `du` visual con barras (`apt install du-dust` en versiones recientes) |

```bash
sudo ncdu -x /        # Analizar el sistema sin salir de la partición raíz
ncdu ~                # Analizar tu home
```

### Gráficas (GUI)

```bash
sudo apt install baobab        # GNOME: "Analizador de uso de disco"
sudo apt install filelight     # KDE: gráfico circular
sudo apt install qdirstat      # Treemap estilo WinDirStat
```

---

## 4. Limpieza de caché y basura en Debian

### 📦 APT (paquetes)

```bash
du -sh /var/cache/apt            # Ver cuánto ocupa

sudo apt clean                   # Borra TODOS los .deb descargados
sudo apt autoclean               # Borra solo .deb obsoletos
sudo apt autoremove --purge      # Quita dependencias huérfanas + su config
```

### 🗑️ Paquetes "removed" con configuración residual

```bash
dpkg -l | grep '^rc'                                   # Listarlos
sudo apt purge $(dpkg -l | awk '/^rc/ {print $2}')     # Purgarlos
```

### 🐧 Kernels antiguos

```bash
dpkg -l 'linux-image*' | grep '^ii'    # Ver kernels instalados
uname -r                               # Kernel en uso (¡NO borrar!)
sudo apt autoremove --purge            # Suele quitar los antiguos
```

### 📜 Logs del sistema (journald)

```bash
journalctl --disk-usage                      # Cuánto ocupan
sudo journalctl --vacuum-size=200M           # Limitar a 200 MB
sudo journalctl --vacuum-time=2weeks         # O borrar más viejos de 2 semanas
```

Para limitarlo de forma permanente, edita `/etc/systemd/journald.conf`:

```ini
[Journal]
SystemMaxUse=200M
```

Y aplica: `sudo systemctl restart systemd-journald`

```bash
# Logs rotados y comprimidos en /var/log
sudo find /var/log -type f -name "*.gz" -delete
sudo find /var/log -type f -name "*.[0-9]" -delete
```

### 👤 Caché de usuario (`~/.cache`)

```bash
du -sh ~/.cache/* 2>/dev/null | sort -rh | head -15    # Qué ocupa más

rm -rf ~/.cache/thumbnails/*          # Miniaturas
rm -rf ~/.cache/mozilla ~/.cache/chromium    # Caché de navegadores (se regenera)
```

> ⚠️ Cierra la aplicación antes de borrar su caché.

### 🛒 Papelera

```bash
du -sh ~/.local/share/Trash

sudo apt install trash-cli
trash-empty              # Vaciar papelera
trash-empty 30           # Solo lo más viejo de 30 días
```

### 🐳 Docker (suele ser un devorador de espacio)

```bash
docker system df                 # Ver uso
docker system prune              # Contenedores parados, redes y capas huérfanas
docker system prune -a --volumes # ⚠️ Agresivo: borra TODO lo no usado, incluidos volúmenes
```

### 📦 Flatpak

```bash
flatpak uninstall --unused       # Runtimes que ya nadie usa
du -sh ~/.var/app/*              # Datos por aplicación
```

### 🐍 / 📗 Gestores de lenguajes

```bash
pip cache purge
npm cache clean --force
yarn cache clean
cargo cache -a        # requiere: cargo install cargo-cache
```

### 💥 Volcados de memoria (coredumps)

```bash
du -sh /var/lib/systemd/coredump
sudo rm -f /var/lib/systemd/coredump/*
```

---

## 5. Herramientas GUI de limpieza

| Herramienta | Instalación | Para qué |
|---|---|---|
| **BleachBit** | `sudo apt install bleachbit` | Limpia caché de apps, navegadores, logs, miniaturas. Ejecuta también como root (`sudo bleachbit` o desde el menú "como administrador") para limpiar APT y logs |
| **Baobab** | `sudo apt install baobab` | Analizar visualmente qué ocupa espacio |
| **Filelight** | `sudo apt install filelight` | Igual, estilo KDE |
| **Synaptic** | `sudo apt install synaptic` | Gestor de paquetes: filtrar "No necesarios/residuales" y borrar |
| **deborphan** | `sudo apt install deborphan` | CLI: `deborphan` lista librerías huérfanas |

> 💡 En **BleachBit**, usa siempre el botón **Vista previa** antes de **Limpiar**.

---

## 6. 🚀 Script de limpieza rápida

Guárdalo como `limpiar.sh`, dale permisos (`chmod +x limpiar.sh`) y ejecútalo con `sudo`:

```bash
#!/bin/bash
set -e

echo "== Espacio antes =="
df -h / | tail -1

echo "== APT =="
apt clean
apt autoremove --purge -y

echo "== Journal (limitar a 200M) =="
journalctl --vacuum-size=200M

echo "== Logs comprimidos antiguos =="
find /var/log -type f -name "*.gz" -delete

echo "== Espacio después =="
df -h / | tail -1
```

---

## 7. Flujo recomendado

1. **¿Qué partición está llena?** → `df -hT -x tmpfs -x devtmpfs`
2. **¿Qué carpeta pesa más?** → `sudo ncdu -x /`
3. **Limpia lo seguro primero** → `apt clean`, `autoremove`, `journalctl --vacuum-size`
4. **Luego lo de usuario** → `~/.cache`, papelera, Docker, Flatpak
5. **Comprueba el resultado** → `df -h /`

---

### ⚠️ Precauciones

- **Nunca** hagas `rm -rf` en `/var/lib`, `/usr` o `/etc` sin saber qué es.
- Revisa con `ls` o `du` antes de borrar.
- `docker system prune -a --volumes` **elimina datos** de volúmenes no usados.
- No borres el kernel que muestra `uname -r`.

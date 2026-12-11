# Creación de usuarios en Linux

Guía práctica para crear, modificar y eliminar usuarios y grupos en sistemas Linux (Debian/Ubuntu, RHEL/CentOS/Fedora y derivados).

> **Nota:** la mayoría de los comandos requieren privilegios de administrador. Usa `sudo` o ejecútalos como `root`.

---

## 1. Conceptos básicos

| Archivo | Contenido |
|---|---|
| `/etc/passwd` | Información de las cuentas (usuario, UID, GID, home, shell) |
| `/etc/shadow` | Contraseñas cifradas y políticas de caducidad |
| `/etc/group` | Definición de grupos y sus miembros |
| `/etc/skel` | Plantilla de archivos copiados al home de un usuario nuevo |
| `/etc/login.defs` | Valores por defecto (rango de UID, caducidad, umask…) |
| `/etc/default/useradd` | Valores por defecto de `useradd` (shell, home base…) |

Estructura de una línea en `/etc/passwd`:

```
usuario:x:UID:GID:comentario:/home/usuario:/bin/bash
```

---

## 2. Crear un usuario

### 2.1 Con `useradd` (disponible en todas las distribuciones)

```bash
sudo useradd -m -s /bin/bash -c "Nombre Completo" usuario1
```

Opciones más habituales:

| Opción | Descripción |
|---|---|
| `-m` | Crea el directorio home (`/home/usuario`) |
| `-d /ruta` | Define un directorio home personalizado |
| `-s /bin/bash` | Establece el shell de inicio de sesión |
| `-c "texto"` | Comentario (nombre completo, departamento…) |
| `-g grupo` | Grupo primario |
| `-G g1,g2` | Grupos secundarios |
| `-u 1500` | Asigna un UID concreto |
| `-e 2026-12-31` | Fecha de caducidad de la cuenta |
| `-r` | Crea una cuenta de sistema (sin home por defecto) |
| `-M` | No crea el directorio home |

Ejemplo completo:

```bash
sudo useradd -m -d /home/maria -s /bin/bash -g desarrollo -G sudo,docker -c "María López" maria
```

### 2.2 Con `adduser` (Debian/Ubuntu, interactivo)

```bash
sudo adduser usuario1
```

Pide la contraseña y los datos del usuario, y crea el home automáticamente.

---

## 3. Asignar o cambiar la contraseña

```bash
sudo passwd usuario1
```

Contraseña no interactiva (útil en scripts):

```bash
echo "usuario1:ContraseñaSegura123" | sudo chpasswd
```

> ⚠️ Evita dejar contraseñas en texto plano en scripts o en el historial de la shell.

Forzar el cambio de contraseña en el primer inicio de sesión:

```bash
sudo passwd -e usuario1
# o bien
sudo chage -d 0 usuario1
```

Bloquear / desbloquear una cuenta:

```bash
sudo passwd -l usuario1   # bloquear
sudo passwd -u usuario1   # desbloquear
```

---

## 4. Gestión de grupos

```bash
# Crear un grupo
sudo groupadd desarrollo

# Añadir un usuario a un grupo secundario (sin quitar los existentes)
sudo usermod -aG desarrollo usuario1

# Cambiar el grupo primario
sudo usermod -g desarrollo usuario1

# Quitar un usuario de un grupo (Debian/Ubuntu)
sudo gpasswd -d usuario1 desarrollo

# Eliminar un grupo
sudo groupdel desarrollo
```

> ⚠️ Usa siempre `-aG` (con la `-a`). Sin ella, `usermod -G` **reemplaza** todos los grupos secundarios.

Dar permisos de administrador:

```bash
# Debian/Ubuntu
sudo usermod -aG sudo usuario1

# RHEL/CentOS/Fedora
sudo usermod -aG wheel usuario1
```

---

## 5. Modificar un usuario existente

```bash
# Cambiar el shell
sudo usermod -s /bin/zsh usuario1

# Cambiar el nombre de usuario
sudo usermod -l nuevonombre usuario1

# Cambiar el home y mover su contenido
sudo usermod -d /home/nuevohome -m usuario1

# Cambiar el comentario
sudo usermod -c "Nuevo Nombre" usuario1

# Establecer fecha de caducidad de la cuenta
sudo usermod -e 2027-01-31 usuario1
```

---

## 6. Política de caducidad de contraseñas (`chage`)

```bash
# Ver la información actual
sudo chage -l usuario1

# Máximo 90 días de validez, mínimo 7, aviso 14 días antes
sudo chage -M 90 -m 7 -W 14 usuario1
```

---

## 7. Eliminar un usuario

```bash
# Elimina la cuenta pero conserva el home
sudo userdel usuario1

# Elimina la cuenta, el home y el buzón de correo
sudo userdel -r usuario1

# Debian/Ubuntu (alternativa)
sudo deluser --remove-home usuario1
```

> ⚠️ Antes de eliminar, comprueba que el usuario no tenga procesos activos: `ps -u usuario1`.

---

## 8. Configurar acceso por clave SSH

```bash
sudo mkdir -p /home/usuario1/.ssh
echo "ssh-ed25519 AAAA... usuario@equipo" | sudo tee /home/usuario1/.ssh/authorized_keys
sudo chmod 700 /home/usuario1/.ssh
sudo chmod 600 /home/usuario1/.ssh/authorized_keys
sudo chown -R usuario1:usuario1 /home/usuario1/.ssh
```

---

## 9. Comprobar y consultar usuarios

```bash
id usuario1                     # UID, GID y grupos
groups usuario1                 # Grupos del usuario
getent passwd usuario1          # Entrada en passwd
getent group desarrollo         # Información de un grupo
cut -d: -f1 /etc/passwd         # Lista de todos los usuarios
who                             # Usuarios conectados ahora
last                            # Historial de accesos
sudo lastlog                    # Último acceso de cada usuario
```

---

## 10. Script de ejemplo: crear usuario automáticamente

```bash
#!/bin/bash
# crear_usuario.sh - Uso: sudo ./crear_usuario.sh nombre "Nombre Completo" [grupo]

set -euo pipefail

if [[ $EUID -ne 0 ]]; then
  echo "Ejecuta este script como root o con sudo." >&2
  exit 1
fi

USUARIO="${1:?Falta el nombre de usuario}"
COMENTARIO="${2:-$USUARIO}"
GRUPO="${3:-}"

if id "$USUARIO" &>/dev/null; then
  echo "El usuario '$USUARIO' ya existe." >&2
  exit 1
fi

# Crear grupo si se indicó y no existe
if [[ -n "$GRUPO" ]] && ! getent group "$GRUPO" &>/dev/null; then
  groupadd "$GRUPO"
fi

useradd -m -s /bin/bash -c "$COMENTARIO" ${GRUPO:+-g "$GRUPO"} "$USUARIO"

# Contraseña temporal aleatoria + cambio obligatorio en el primer login
PASS="$(openssl rand -base64 12)"
echo "$USUARIO:$PASS" | chpasswd
chage -d 0 "$USUARIO"

echo "Usuario creado: $USUARIO"
echo "Contraseña temporal: $PASS (deberá cambiarla al iniciar sesión)"
```

Dar permisos y ejecutar:

```bash
chmod +x crear_usuario.sh
sudo ./crear_usuario.sh maria "María López" desarrollo
```

---

## 11. Buenas prácticas

- Usa **contraseñas robustas** o, mejor, **autenticación por clave SSH**.
- Aplica el **principio de mínimo privilegio**: no des `sudo` si no es necesario.
- Fuerza el **cambio de contraseña** en el primer acceso.
- Establece **caducidad** para cuentas temporales o de externos.
- **Bloquea** (`passwd -l`) en lugar de borrar cuando necesites conservar datos para auditoría.
- Revisa periódicamente `lastlog` y elimina las cuentas sin uso.
- Para entornos con muchos usuarios, considera **LDAP / FreeIPA / Active Directory**.

---

## 12. Resumen rápido (chuleta)

```bash
sudo useradd -m -s /bin/bash -c "Nombre" usuario   # crear
sudo passwd usuario                                # contraseña
sudo usermod -aG sudo usuario                      # dar sudo (Debian/Ubuntu)
sudo usermod -aG wheel usuario                     # dar sudo (RHEL/Fedora)
sudo passwd -l usuario                             # bloquear
sudo userdel -r usuario                            # eliminar con home
id usuario                                         # comprobar
```

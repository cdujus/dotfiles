# Permisos y grupos en Linux

Guía práctica sobre el modelo de permisos de Linux: propietarios, grupos, permisos básicos, permisos especiales y ACL.

> **Nota:** algunos comandos requieren privilegios de administrador (`sudo`).

---

## 1. Conceptos básicos

Cada archivo y directorio tiene:

- Un **propietario** (usuario).
- Un **grupo** propietario.
- Tres conjuntos de permisos: **usuario (u)**, **grupo (g)** y **otros (o)**.

Ver permisos con `ls -l`:

```bash
ls -l archivo.txt
# -rw-r--r-- 1 maria desarrollo 1024 Oct 30 10:00 archivo.txt
```

Desglose de `-rw-r--r--`:

```
-   rw-   r--   r--
│    │     │     │
│    │     │     └── otros (o)
│    │     └──────── grupo (g)
│    └────────────── usuario/propietario (u)
└─────────────────── tipo (- archivo, d directorio, l enlace)
```

---

## 2. Tipos de permisos

| Símbolo | Valor | En archivos | En directorios |
|---|---|---|---|
| `r` | 4 | Leer el contenido | Listar el contenido |
| `w` | 2 | Modificar el contenido | Crear, borrar y renombrar dentro |
| `x` | 1 | Ejecutar | Entrar (`cd`) y acceder a su contenido |

### Notación octal

Se suman los valores de cada conjunto:

| Octal | Símbolos | Significado |
|---|---|---|
| `7` | `rwx` | Todo |
| `6` | `rw-` | Lectura y escritura |
| `5` | `r-x` | Lectura y ejecución |
| `4` | `r--` | Solo lectura |
| `0` | `---` | Sin permisos |

Ejemplos habituales:

| Permiso | Uso típico |
|---|---|
| `644` (`rw-r--r--`) | Archivos normales |
| `600` (`rw-------`) | Archivos privados (claves, configuraciones sensibles) |
| `755` (`rwxr-xr-x`) | Scripts y directorios |
| `700` (`rwx------`) | Directorios privados (`~/.ssh`) |
| `775` (`rwxrwxr-x`) | Directorios compartidos por un grupo |

---

## 3. Cambiar permisos con `chmod`

### Modo simbólico

```bash
chmod u+x script.sh        # añadir ejecución al propietario
chmod g-w archivo.txt      # quitar escritura al grupo
chmod o-rwx archivo.txt    # quitar todo a otros
chmod a+r archivo.txt      # dar lectura a todos (a = all)
chmod u=rw,g=r,o= archivo  # establecer permisos exactos
```

### Modo octal

```bash
chmod 644 archivo.txt
chmod 755 script.sh
chmod 600 clave.pem
```

### Recursivo

```bash
chmod -R 755 /ruta/directorio
```

> ⚠️ Evita `chmod -R 777`. Da acceso total a cualquier usuario y es un riesgo de seguridad.

Truco: aplicar permisos distintos a archivos y directorios:

```bash
find /ruta -type d -exec chmod 755 {} \;
find /ruta -type f -exec chmod 644 {} \;
```

---

## 4. Cambiar propietario y grupo

### `chown`

```bash
sudo chown maria archivo.txt              # cambiar propietario
sudo chown maria:desarrollo archivo.txt   # propietario y grupo
sudo chown :desarrollo archivo.txt        # solo el grupo
sudo chown -R maria:desarrollo /proyecto  # recursivo
```

### `chgrp`

```bash
sudo chgrp desarrollo archivo.txt
sudo chgrp -R desarrollo /proyecto
```

---

## 5. Gestión de grupos

### Consultar

```bash
groups                      # grupos del usuario actual
groups maria                # grupos de otro usuario
id maria                    # UID, GID y grupos
getent group desarrollo     # miembros de un grupo
cat /etc/group              # todos los grupos
```

### Crear, modificar y eliminar

```bash
sudo groupadd desarrollo             # crear
sudo groupadd -g 2000 desarrollo     # crear con GID concreto
sudo groupmod -n dev desarrollo      # renombrar
sudo groupdel dev                    # eliminar
```

### Añadir y quitar usuarios

```bash
sudo usermod -aG desarrollo maria    # añadir (sin quitar otros grupos)
sudo gpasswd -a maria desarrollo     # añadir (alternativa)
sudo gpasswd -d maria desarrollo     # quitar del grupo
sudo usermod -g desarrollo maria     # cambiar grupo primario
```

> ⚠️ Usa siempre `-aG`. Sin la `-a`, `usermod -G` **reemplaza** todos los grupos secundarios.

> 💡 Los cambios de grupo se aplican en la **siguiente sesión**. Para probar sin cerrar sesión: `newgrp desarrollo`.

---

## 6. Permisos especiales

| Permiso | Octal | Efecto |
|---|---|---|
| **SUID** | `4000` | El archivo se ejecuta con los privilegios de su **propietario** |
| **SGID** | `2000` | En archivos: se ejecuta con el **grupo** propietario. En directorios: los archivos nuevos heredan el grupo del directorio |
| **Sticky bit** | `1000` | En directorios: solo el propietario del archivo (o root) puede borrarlo |

### SUID

```bash
sudo chmod u+s /usr/local/bin/programa
sudo chmod 4755 /usr/local/bin/programa
# Ejemplo real: /usr/bin/passwd (-rwsr-xr-x)
```

### SGID en directorios compartidos

```bash
sudo chmod g+s /proyecto
sudo chmod 2775 /proyecto
```

### Sticky bit

```bash
sudo chmod +t /compartido
sudo chmod 1777 /compartido
# Ejemplo real: /tmp (drwxrwxrwt)
```

### Buscar archivos con SUID/SGID (auditoría)

```bash
sudo find / -perm -4000 -type f 2>/dev/null   # SUID
sudo find / -perm -2000 -type f 2>/dev/null   # SGID
```

---

## 7. umask: permisos por defecto

La `umask` define qué permisos se **restan** al crear archivos y directorios nuevos.

```bash
umask          # ver valor actual (ej. 0022)
umask 027      # cambiar para la sesión actual
```

| umask | Archivos nuevos | Directorios nuevos |
|---|---|---|
| `022` | `644` | `755` |
| `027` | `640` | `750` |
| `077` | `600` | `700` |

Base: archivos `666`, directorios `777`, menos la umask.

Para hacerlo permanente, añade `umask 027` a `~/.bashrc`, `~/.profile` o `/etc/profile`.

---

## 8. ACL: permisos más granulares

Las ACL permiten dar permisos a usuarios o grupos concretos sin cambiar el propietario ni el grupo.

```bash
# Instalar (si no está disponible)
sudo apt install acl          # Debian/Ubuntu
sudo dnf install acl          # RHEL/Fedora

# Ver ACL
getfacl archivo.txt

# Dar permisos a un usuario
setfacl -m u:pedro:rw archivo.txt

# Dar permisos a un grupo
setfacl -m g:soporte:r archivo.txt

# ACL por defecto en un directorio (heredada por archivos nuevos)
setfacl -d -m g:soporte:rwx /proyecto

# Recursivo
setfacl -R -m u:pedro:rwx /proyecto

# Quitar una entrada
setfacl -x u:pedro archivo.txt

# Quitar todas las ACL
setfacl -b archivo.txt
```

Un `+` al final de los permisos en `ls -l` indica que el archivo tiene ACL (`-rw-rw-r--+`).

---

## 9. Atributos especiales (`chattr`)

Complementan los permisos, incluso frente a `root` (en sistemas de archivos ext4/xfs).

```bash
sudo chattr +i archivo.txt    # inmutable: no se puede modificar, borrar ni renombrar
sudo chattr -i archivo.txt    # quitar inmutabilidad
sudo chattr +a registro.log   # solo añadir (append-only)
lsattr archivo.txt            # ver atributos
```

---

## 10. Permisos de administrador: `sudo`

```bash
sudo visudo                              # editar /etc/sudoers de forma segura
sudo visudo -f /etc/sudoers.d/desarrollo # configuración modular
```

Ejemplos de reglas:

```
# Un grupo completo con sudo
%desarrollo ALL=(ALL:ALL) ALL

# Usuario que solo puede reiniciar un servicio, sin contraseña
maria ALL=(root) NOPASSWD: /bin/systemctl restart nginx
```

Grupos de administración por defecto:

- Debian/Ubuntu: grupo `sudo`
- RHEL/CentOS/Fedora: grupo `wheel`

> ⚠️ Edita siempre con `visudo`: valida la sintaxis y evita dejar el sistema sin acceso `sudo`.

---

## 11. Caso práctico: directorio compartido para un equipo

Objetivo: un directorio `/srv/proyecto` donde el grupo `desarrollo` pueda leer y escribir, los archivos nuevos hereden el grupo y nadie ajeno al grupo tenga acceso.

```bash
# 1. Crear el grupo y añadir usuarios
sudo groupadd desarrollo
sudo usermod -aG desarrollo maria
sudo usermod -aG desarrollo pedro

# 2. Crear el directorio
sudo mkdir -p /srv/proyecto

# 3. Asignar propietario y grupo
sudo chown root:desarrollo /srv/proyecto

# 4. Permisos: rwx para propietario y grupo, nada para otros + SGID
sudo chmod 2770 /srv/proyecto

# 5. (Opcional) umask de grupo para que los archivos nuevos sean editables por el grupo
#    Añadir "umask 007" al perfil de los usuarios

# 6. Verificar
ls -ld /srv/proyecto
# drwxrws--- 2 root desarrollo 4096 Oct 30 10:30 /srv/proyecto
```

---

## 12. Diagnóstico de problemas de permisos

```bash
ls -l archivo                  # permisos, propietario y grupo
ls -ld /ruta/directorio        # permisos del propio directorio
namei -l /ruta/completa/archivo   # permisos de TODA la ruta
id usuario                     # grupos efectivos del usuario
sudo -u maria test -r archivo && echo "puede leer"   # probar como otro usuario
getfacl archivo                # revisar ACL
lsattr archivo                 # revisar atributos
```

Causas comunes de «Permission denied»:

1. Falta el permiso `x` en algún directorio de la ruta.
2. El usuario no pertenece al grupo (o no ha iniciado sesión de nuevo tras añadirlo).
3. Hay una ACL o un atributo inmutable que lo impide.
4. SELinux/AppArmor bloquean el acceso (revisa `ausearch -m avc` o `aa-status`).

---

## 13. Buenas prácticas

- Aplica el **principio de mínimo privilegio**: da solo los permisos necesarios.
- Usa **grupos** para gestionar el acceso en lugar de permisos para «otros».
- Evita `777`; usa grupos, SGID o ACL en su lugar.
- Protege claves y credenciales con `600` (y `~/.ssh` con `700`).
- Usa **SGID** en directorios compartidos para que los archivos hereden el grupo.
- Audita periódicamente los archivos con **SUID/SGID** y los permisos de escritura globales.
- Edita `sudoers` siempre con `visudo` y prefiere archivos en `/etc/sudoers.d/`.

---

## 14. Resumen rápido (chuleta)

```bash
chmod 644 archivo                 # permisos octal
chmod u+x script.sh               # permisos simbólico
chown usuario:grupo archivo       # propietario y grupo
sudo groupadd equipo              # crear grupo
sudo usermod -aG equipo usuario   # añadir usuario a grupo
sudo chmod 2770 /srv/equipo       # directorio compartido con SGID
setfacl -m u:pedro:rw archivo     # ACL para un usuario
getfacl archivo                   # ver ACL
namei -l /ruta/archivo            # depurar permisos de la ruta
```

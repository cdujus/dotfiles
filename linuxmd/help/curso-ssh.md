# Curso de SSH

Curso práctico por lecciones. Los ejercicios usan una VM Debian local en QEMU, accesible en `127.0.0.1:2222` (reenvío `hostfwd=tcp::2222-:22`). Si no usas QEMU, sustituye por la IP y el puerto de tu servidor.

---

## Lección 1: Qué es SSH

**SSH (Secure Shell)** permite conectarte de forma cifrada a otra máquina para ejecutar comandos, transferir archivos y crear túneles de red. Sustituye a protocolos inseguros como Telnet, FTP o rlogin.

- **Servidor:** `sshd` (paquete `openssh-server`), escucha por defecto en el puerto **22**.
- **Cliente:** `ssh` (paquete `openssh-client`).
- Todo el tráfico va cifrado y se autentica al servidor mediante su **clave de host**.

```bash
ssh --version
```

**Ejercicio:** comprueba que tienes el cliente instalado y la versión.

---

## Lección 2: Primera conexión

Sintaxis básica:

```bash
ssh usuario@host
ssh -p 2222 usuario@host     # puerto distinto del 22
```

Ejemplo con tu VM:

```bash
ssh -p 2222 mauricio@127.0.0.1
```

### La huella del servidor (fingerprint)

La primera vez verás:

```
The authenticity of host '[127.0.0.1]:2222' can't be established.
ED25519 key fingerprint is SHA256:xxxx...
Are you sure you want to continue connecting (yes/no)?
```

Si aceptas, la clave se guarda en `~/.ssh/known_hosts`. En conexiones posteriores, SSH comprueba que sea la misma. Si cambia, verás el aviso **«REMOTE HOST IDENTIFICATION HAS CHANGED»**.

Causas legítimas: reinstalaste el servidor, recreaste la VM o reutilizaste la IP/puerto. Solución:

```bash
ssh-keygen -R '[127.0.0.1]:2222'
```

Causa preocupante: alguien intercepta la conexión (ataque *man-in-the-middle*). En servidores reales, **verifica la huella por otro canal** antes de borrar la entrada.

Para ver la huella desde el propio servidor:

```bash
ssh-keygen -lf /etc/ssh/ssh_host_ed25519_key.pub
```

**Ejercicio:** conéctate a tu VM, sal con `exit` y vuelve a entrar. Mira el contenido de `~/.ssh/known_hosts`.

---

## Lección 3: Ejecutar comandos remotos

No hace falta abrir una sesión interactiva:

```bash
ssh -p 2222 mauricio@127.0.0.1 'uname -a'
ssh -p 2222 mauricio@127.0.0.1 'df -h && free -h'
```

Con tuberías (el pipe se evalúa en el lado indicado por las comillas):

```bash
ssh -p 2222 mauricio@127.0.0.1 'cat /var/log/syslog' | grep error   # filtra en local
ssh -p 2222 mauricio@127.0.0.1 'cat /var/log/syslog | grep error'   # filtra en remoto
```

Ejecutar un script local en el servidor:

```bash
ssh -p 2222 mauricio@127.0.0.1 'bash -s' < mi_script.sh
```

**Ejercicio:** muestra el uso de disco de tu VM sin abrir sesión interactiva.

---

## Lección 4: Autenticación con claves

Las claves son más seguras y cómodas que las contraseñas. Constan de:

- **Clave privada** (`~/.ssh/id_ed25519`): secreta, nunca se comparte.
- **Clave pública** (`~/.ssh/id_ed25519.pub`): se copia al servidor.

### 4.1 Generar el par de claves (en tu máquina)

```bash
ssh-keygen -t ed25519 -C "nien@mi-equipo"
```

- Acepta la ruta por defecto.
- **Pon una passphrase** para proteger la clave privada.

Permisos correctos:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
```

### 4.2 Copiar la clave pública al servidor

```bash
ssh-copy-id -p 2222 mauricio@127.0.0.1
```

Esto añade tu clave pública a `~/.ssh/authorized_keys` en el servidor. Ahora:

```bash
ssh -p 2222 mauricio@127.0.0.1    # ya no pide la contraseña del usuario (sí la passphrase de la clave)
```

Copia manual (si no tienes `ssh-copy-id`):

```bash
cat ~/.ssh/id_ed25519.pub | ssh -p 2222 mauricio@127.0.0.1 \
  'mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```

**Ejercicio:** genera una clave, cópiala a la VM y conéctate sin contraseña de usuario.

---

## Lección 5: ssh-agent (no teclear la passphrase cada vez)

```bash
eval "$(ssh-agent -s)"     # iniciar el agente (en KDE suele estar ya activo)
ssh-add ~/.ssh/id_ed25519  # cargar la clave
ssh-add -l                 # listar claves cargadas
```

Para que se recuerde, en `~/.ssh/config`:

```
Host *
    AddKeysToAgent yes
```

En KDE Plasma también puedes usar **KWallet** con `ksshaskpass` para guardar la passphrase.

---

## Lección 6: El archivo `~/.ssh/config`

Evita comandos largos definiendo alias:

```
Host vm-debian
    HostName 127.0.0.1
    Port 2222
    User mauricio
    IdentityFile ~/.ssh/id_ed25519

Host servidor-web
    HostName 203.0.113.10
    User admin
    ServerAliveInterval 60
```

Uso:

```bash
ssh vm-debian
scp archivo.txt vm-debian:~/
```

Opciones útiles:

| Opción | Función |
|---|---|
| `ServerAliveInterval 60` | Envía un latido cada 60 s para que no se corte la conexión |
| `IdentitiesOnly yes` | Usa solo la clave indicada |
| `ForwardAgent yes` | Reenvía tu agente (úsalo solo con servidores de confianza) |
| `ProxyJump bastion` | Salta a través de otro servidor |
| `Compression yes` | Comprime el tráfico (útil en enlaces lentos) |

> Para VMs de laboratorio que recreas a menudo, puedes añadir `UserKnownHostsFile /dev/null` y `StrictHostKeyChecking no`. **No lo hagas con servidores reales.**

**Ejercicio:** crea el alias `vm-debian` y conéctate con `ssh vm-debian`.

---

## Lección 7: Transferir archivos

### scp (copia sencilla)

```bash
scp archivo.txt vm-debian:~/            # local → remoto
scp vm-debian:~/archivo.txt ./          # remoto → local
scp -r carpeta/ vm-debian:~/            # directorio completo
scp -P 2222 archivo.txt mauricio@127.0.0.1:~/   # puerto con -P (mayúscula)
```

### rsync (sincronización eficiente)

```bash
rsync -avz --progress carpeta/ vm-debian:~/carpeta/
rsync -avz --delete carpeta/ vm-debian:~/carpeta/   # refleja también los borrados
rsync -avzn carpeta/ vm-debian:~/carpeta/           # -n = simulación
```

> Atención a la barra final: `carpeta/` copia el **contenido**; `carpeta` copia el directorio entero.

Con puerto distinto sin alias: `rsync -avz -e "ssh -p 2222" ...`

### sftp (sesión interactiva)

```bash
sftp vm-debian
sftp> ls
sftp> put archivo.txt
sftp> get informe.pdf
sftp> exit
```

### sshfs (montar un directorio remoto)

```bash
sudo apt install sshfs
mkdir ~/vm
sshfs vm-debian:/home/mauricio ~/vm
fusermount -u ~/vm          # desmontar
```

**Ejercicio:** copia un archivo a la VM con `scp` y recupéralo con `rsync`.

---

## Lección 8: Túneles (port forwarding)

### 8.1 Túnel local (`-L`): acceder a un servicio remoto como si fuera local

```bash
ssh -L 8080:localhost:80 vm-debian
```

Ahora `http://localhost:8080` en tu equipo muestra el puerto 80 de la VM. Formato: `-L puerto_local:destino:puerto_destino`.

Ejemplo para una base de datos que solo escucha en la VM:

```bash
ssh -L 5432:localhost:5432 vm-debian
```

### 8.2 Túnel remoto (`-R`): exponer un servicio local en el servidor

```bash
ssh -R 9000:localhost:3000 vm-debian
```

El puerto 9000 de la VM apunta a tu puerto 3000 local.

### 8.3 Proxy SOCKS dinámico (`-D`)

```bash
ssh -D 1080 -N vm-debian
```

Configura el navegador para usar un proxy SOCKS5 en `localhost:1080` y tu tráfico saldrá por el servidor.

### 8.4 Opciones útiles

| Opción | Función |
|---|---|
| `-N` | No ejecuta comando, solo mantiene el túnel |
| `-f` | Pasa a segundo plano |
| `-T` | No asigna terminal |

```bash
ssh -fNT -L 8080:localhost:80 vm-debian
```

**Ejercicio:** instala `nginx` en la VM y accede a su página desde tu navegador con un túnel `-L`.

---

## Lección 9: Saltar entre servidores (ProxyJump)

Para llegar a una máquina interna a través de un servidor intermedio (bastión):

```bash
ssh -J usuario@bastion usuario@servidor-interno
```

En `~/.ssh/config`:

```
Host interno
    HostName 10.0.0.5
    User admin
    ProxyJump bastion
```

---

## Lección 10: Configurar y proteger el servidor (`sshd_config`)

Archivo: `/etc/ssh/sshd_config` (en Debian también se pueden usar archivos en `/etc/ssh/sshd_config.d/*.conf`).

Configuración recomendada:

```
Port 22
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers mauricio
MaxAuthTries 3
LoginGraceTime 30
X11Forwarding no
```

Antes de recargar, **valida la sintaxis**:

```bash
sudo sshd -t
sudo systemctl reload ssh
```

> ⚠️ **No pongas `PasswordAuthentication no` hasta haber comprobado que entras con clave.** Mantén una sesión abierta mientras pruebas en otra terminal para no quedarte fuera.

Otras medidas:

- **Cambiar el puerto** reduce el ruido en los logs, pero no es seguridad real.
- **fail2ban** bloquea IPs con intentos fallidos repetidos: `sudo apt install fail2ban`.
- **Firewall:** permite solo el puerto SSH necesario (`ufw allow 22/tcp`).
- **Mantén el sistema actualizado.**
- Revisa los intentos de acceso: `sudo journalctl -u ssh` o `/var/log/auth.log`.

**Ejercicio:** en tu VM, desactiva el acceso por contraseña (solo tras comprobar que entras con clave) y verifica que desde otra clave/usuario sin autorizar te rechaza.

---

## Lección 11: Diagnóstico de problemas

### Modo verbose

```bash
ssh -v vm-debian      # -vv o -vvv para más detalle
```

### Tabla de errores comunes

| Mensaje | Causa probable | Solución |
|---|---|---|
| `Connection refused` | `sshd` no está activo o puerto incorrecto | `systemctl status ssh`, revisar `hostfwd` |
| `Connection timed out` | Firewall, IP/puerto erróneo, sin reenvío | Revisar red y firewall |
| `Permission denied (publickey)` | Clave no autorizada o permisos incorrectos | Revisar `authorized_keys` y permisos |
| `Permission denied, please try again` | Contraseña errónea o usuario no permitido | Comprobar usuario y `AllowUsers` |
| `Host key verification failed` | Clave del servidor cambiada | `ssh-keygen -R '[host]:puerto'` (tras verificar) |
| `Too many authentication failures` | Demasiadas claves en el agente | Usa `IdentitiesOnly yes` |

### Comprobaciones en el servidor

```bash
systemctl status ssh
ss -tlnp | grep :22
sudo sshd -t
sudo journalctl -u ssh -f       # seguir el log en vivo
```

### Permisos correctos en el servidor

```bash
chmod 755 ~
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

Si el home del usuario o `.ssh` tienen permisos de escritura para otros, `sshd` rechaza las claves.

---

## Lección 12: Utilidades extra

**tmux / screen:** mantienen la sesión viva aunque se corte la conexión.

```bash
ssh vm-debian
tmux new -s trabajo
# desconectas...
tmux attach -t trabajo
```

**Multiplexado de conexiones** (reutiliza una conexión ya abierta, más rápido):

```
Host *
    ControlMaster auto
    ControlPath ~/.ssh/cm-%r@%h:%p
    ControlPersist 10m
```

**Ejecutar aplicaciones gráficas** (reenvío X11, si está habilitado en el servidor):

```bash
ssh -X vm-debian
```

**Escape de sesión:** si la sesión se queda colgada, pulsa `Enter` y después `~.` para cerrarla.

---

## Chuleta rápida

```bash
ssh usuario@host                        # conectar
ssh -p 2222 usuario@host                # puerto distinto
ssh-keygen -t ed25519                   # generar claves
ssh-copy-id usuario@host                # copiar clave pública
ssh-keygen -R host                      # borrar huella antigua
scp archivo host:~/                     # copiar archivo
rsync -avz carpeta/ host:~/carpeta/     # sincronizar
ssh -L 8080:localhost:80 host           # túnel local
ssh -D 1080 -N host                     # proxy SOCKS
ssh -J bastion interno                  # salto
ssh -v host                             # depurar
sudo sshd -t                            # validar configuración del servidor
```

---

## Proyecto final

Con tu VM de Debian, completa este recorrido:

1. Crea un par de claves `ed25519` con passphrase.
2. Copia la clave pública a la VM con `ssh-copy-id`.
3. Configura el alias `vm-debian` en `~/.ssh/config`.
4. Instala `nginx` en la VM y accede a su web con un túnel `-L`.
5. Sincroniza una carpeta con `rsync`.
6. Endurece `sshd_config`: sin root, sin contraseñas, solo tu usuario.
7. Instala `fail2ban` y comprueba su estado con `sudo fail2ban-client status sshd`.

# Pausar actualizaciones de paquetes (Debian/Ubuntu)

Guía rápida para evitar que un paquete se actualice, y cómo volver a actualizarlo después.

---

## 1. Método recomendado: `apt-mark hold`

Congela el paquete en su versión actual. Ni `apt upgrade` ni `apt full-upgrade` lo tocan (tampoco `unattended-upgrades`).

```bash
# Congelar
sudo apt-mark hold nombre-paquete

# Ver qué paquetes están congelados
apt-mark showhold

# Descongelar
sudo apt-mark unhold nombre-paquete
```

Actualizar solo ese paquete cuando quieras:

```bash
sudo apt-mark unhold nombre-paquete
sudo apt update && sudo apt install --only-upgrade nombre-paquete
sudo apt-mark hold nombre-paquete   # volver a congelar si quieres
```

**Ventajas:** simple, reversible, mantienes el repo y sus claves.
**Aviso:** un paquete en `hold` puede dar conflictos si otro paquete exige una versión más nueva.

---

## 2. Pinning por versión (`/etc/apt/preferences.d/`)

Útil si quieres fijar una versión concreta o impedir que un repo concreto suba un paquete.

Fijar a una versión:

```
# /etc/apt/preferences.d/nombre-paquete
Package: nombre-paquete
Pin: version 1.2.3*
Pin-Priority: 1001
```

Bloquear que se instale/actualice desde cualquier origen:

```
Package: nombre-paquete
Pin: release *
Pin-Priority: -1
```

Comprobar el efecto:

```bash
apt-cache policy nombre-paquete
```

**Aviso:** una prioridad > 1000 permite incluso bajar de versión; úsala con cuidado.

---

## 3. Quitar el repositorio (método drástico)

Se borra el archivo de `/etc/apt/sources.list.d/` y apt deja de ver versiones nuevas.

```bash
sudo rm /etc/apt/sources.list.d/nombre-repo.list      # o .sources
sudo rm /etc/apt/keyrings/nombre-repo.gpg              # clave asociada (ruta puede variar)
sudo rm /etc/apt/preferences.d/nombre-repo             # si había pinning
sudo apt update
```

**Consecuencias:**
- El paquete sigue instalado y funcionando.
- No recibe parches ni versiones nuevas.
- Aparece como `[installed,local]` en `apt list --installed`.
- Puede complicar un futuro cambio de versión de la distro.

Ver paquetes sin repositorio de origen:

```bash
apt list --installed 2>/dev/null | grep -F '[installed,local]'
```

---

## 4. Excluir de actualizaciones automáticas

Si usas `unattended-upgrades`, el `hold` ya se respeta. Para excluir sin congelar:

```
# /etc/apt/apt.conf.d/50unattended-upgrades
Unattended-Upgrade::Package-Blacklist {
    "nombre-paquete";
};
```

---

## 5. Otros gestores de paquetes

### Snap

```bash
sudo snap refresh --hold nombre-snap          # pausar
sudo snap refresh --unhold nombre-snap        # reanudar
snap list --all                               # ver estado
```

### Flatpak

```bash
flatpak mask com.ejemplo.App                  # impedir actualización
flatpak mask                                  # listar enmascarados
flatpak mask --remove com.ejemplo.App         # quitar la máscara
```

---

## Cuál elegir

| Situación | Método |
|---|---|
| Quiero congelar una app y poder actualizarla cuando quiera | `apt-mark hold` |
| Quiero una versión exacta o bloquear un repo concreto | Pinning |
| Ya no quiero nada de ese repo | Quitar repo (y mejor desinstalar antes) |
| Solo quiero evitar actualizaciones automáticas | Blacklist en unattended-upgrades |

---

## Ejemplo: Spotify + Spicetify

Spicetify modifica archivos de `/usr/share/spotify`; una actualización de Spotify los pisa y rompe el tema/extensiones.

```bash
# Congelar Spotify
sudo apt-mark hold spotify-client

# Para actualizar a propósito
sudo apt-mark unhold spotify-client
sudo apt update && sudo apt install --only-upgrade spotify-client
spicetify backup apply        # reaplicar Spicetify tras actualizar
sudo apt-mark hold spotify-client
```

**Nota:** Spotify puede dejar de aceptar clientes muy antiguos; si pasa, hay que actualizar sí o sí.

---

## Registro de paquetes congelados

Apunta aquí lo que congeles, para acordarte del motivo:

| Paquete | Versión | Fecha | Motivo |
|---|---|---|---|
| spotify-client | | | Compatibilidad con Spicetify |

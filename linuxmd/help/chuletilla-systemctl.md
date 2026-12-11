# Chuletilla de systemctl (systemd)

> Servicios del sistema: `sudo systemctl ...`
> Servicios de tu usuario (PipeWire, Flatpak, etc.): `systemctl --user ...` (sin sudo)

---

## 1. Ver qué hay corriendo

```bash
# Servicios en ejecución ahora
systemctl list-units --type=service --state=running

# Todos los servicios (activos, inactivos, fallidos)
systemctl list-units --type=service --all

# Servicios que han fallado
systemctl --failed

# Estado de un servicio concreto
systemctl status nombre

# ¿Está activo? (active / inactive)
systemctl is-active nombre

# ¿Arranca con el sistema? (enabled / disabled)
systemctl is-enabled nombre

# Servicios de mi usuario
systemctl --user list-units --type=service --state=running
```

Para salir de `status` o de listas largas: `q`.

---

## 2. Ver qué hay disponible

```bash
# Todos los servicios instalados
systemctl list-unit-files --type=service

# Solo los que arrancan al iniciar
systemctl list-unit-files --type=service --state=enabled

# Solo los desactivados
systemctl list-unit-files --type=service --state=disabled

# Timers (tareas programadas)
systemctl list-timers

# Buscar un servicio por nombre
systemctl list-unit-files | grep -i nombre
```

---

## 3. Arrancar, parar y reiniciar (ahora mismo)

```bash
sudo systemctl start nombre       # iniciar
sudo systemctl stop nombre        # parar
sudo systemctl restart nombre     # parar y volver a iniciar
sudo systemctl reload nombre      # recargar config sin parar (si lo soporta)
```

---

## 4. Activar o desactivar al arrancar el sistema

```bash
sudo systemctl enable nombre          # arrancar en cada inicio
sudo systemctl disable nombre         # no arrancar en cada inicio
sudo systemctl enable --now nombre    # activar al inicio Y arrancar ya
sudo systemctl disable --now nombre   # desactivar al inicio Y parar ya
```

---

## 5. Bloquear un servicio del todo

```bash
sudo systemctl mask nombre      # impide que se inicie, ni a mano ni como dependencia
sudo systemctl unmask nombre    # deshace el bloqueo
```

---

## 6. Logs (journalctl)

```bash
journalctl -u nombre -b          # logs desde el último arranque
journalctl -u nombre -f          # seguir en vivo (Ctrl+C para salir)
journalctl -u nombre -n 50       # últimas 50 líneas
journalctl -p err -b             # solo errores del arranque actual
```

---

## 7. Otros comandos útiles

```bash
sudo systemctl daemon-reload         # tras editar o crear archivos .service
systemctl cat nombre                 # ver el archivo de configuración
sudo systemctl edit nombre           # crear un override sin tocar el original
systemctl list-dependencies nombre   # ver de qué depende
systemd-analyze blame                # qué tarda más en el arranque
```

---

## 8. Apagar y reiniciar el equipo

```bash
sudo systemctl reboot       # reiniciar
sudo systemctl poweroff     # apagar
sudo systemctl suspend      # suspender
```

---

## Ejemplos rápidos

```bash
# ¿Funciona el firewall?
systemctl status ufw

# Activar el firewall al arrancar y arrancarlo ya
sudo systemctl enable --now ufw

# Reiniciar la red
sudo systemctl restart NetworkManager

# Ver por qué falló algo
systemctl --failed
journalctl -u nombre -b
```

---

## Notas

- El sufijo `.service` es opcional: `systemctl status sddm` = `systemctl status sddm.service`.
- `enable` / `disable` **no** arrancan ni paran el servicio, solo cambian lo que pasa al iniciar. Para ambas cosas usa `--now`.
- Con `--user` no uses `sudo`.

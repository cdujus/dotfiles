# Flatpak y el driver NVIDIA 580

Leer con:  `glow -p flatpak-nvidia-580.md`

---

## Que pasa al cambiar de driver

Flatpak NO usa las librerias NVIDIA de tu sistema. Usa una extension
propia con la version exacta del driver:

```
org.freedesktop.Platform.GL.nvidia-<version>
```

Al pasar de la 550 a la 580, la extension vieja ya no coincide.
Las apps arrancan igualmente, pero pueden:

- Caer a renderizado por CPU (llvmpipe)
- Fallar con Vulkan, OpenGL pesado o CUDA

Nada se rompe de forma permanente. Solo hay que instalar la extension
que coincida con tu driver.

---

## 1. Ver tu version exacta del driver

```bash
nvidia-smi --query-gpu=driver_version --format=csv,noheader
```

Ejemplo de salida: `580.xx.xx`

En Flatpak las versiones se escriben con guiones: `580-xx-xx`.

---

## 2. Actualizar Flatpak

Normalmente esto instala la extension correcta solo:

```bash
flatpak update
```

---

## 3. Comprobar si se instalo

```bash
flatpak list --runtime | grep -i nvidia
```

Deberias ver `org.freedesktop.Platform.GL.nvidia-580-xx-xx`.

---

## 4. Si no aparece, instalarla a mano

Buscar versiones disponibles:

```bash
flatpak remote-ls flathub | grep -i GL.nvidia-580
```

Instalar (cambia XX-XX por tu version):

```bash
flatpak install flathub org.freedesktop.Platform.GL.nvidia-580-XX-XX
```

Solo si usas apps de 32 bits (Steam, Wine):

```bash
flatpak install flathub org.freedesktop.Platform.GL32.nvidia-580-XX-XX
```

---

## 5. Limpiar restos de la 550

```bash
flatpak uninstall --unused
```

---

## 6. Si tu version exacta NO esta en Flathub

La extension debe coincidir exactamente con tu driver. Opciones:

1. Reinstalar con el .run una version 580 que si este publicada en
   Flathub (compara la lista del paso 4 con la carpeta de descargas
   de NVIDIA).
2. Esperar a que la publiquen. Mientras tanto las apps Flatpak
   funcionaran con renderizado por CPU.

Si reinstalas el .run, recuerda parar sddm y hacerlo desde TTY:

```bash
sudo systemctl stop sddm
sudo sh NVIDIA-Linux-x86_64-580.xx.xx.run --dkms
```

---

## 7. Probar que funciona

Abre una app Flatpak que use GPU y ejecuta:

```bash
flatpak run --command=sh <app-id>
nvidia-smi
```

Si `nvidia-smi` ve la GPU dentro del sandbox, el runtime coincide.

Para ver el ID de una app:

```bash
flatpak list --app
```

---

## Cada vez que actualices el driver

Repite los pasos 1 a 5. La extension debe coincidir siempre con la
version instalada en el sistema.

---

## Atajos en glow

- Salir: `q`
- Buscar: `/`
- Bajar/subir: `j` / `k` o flechas

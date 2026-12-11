# Guía: HDD externo en Linux (ext4, montaje automático y SMART)

Guía general para preparar un disco duro externo como almacenamiento de datos en Linux: elegir sistema de archivos, particionar, montar automáticamente al arrancar y vigilar la salud del disco.

---

## 1. Elección del sistema de archivos

| Tema | Decisión | Motivo |
|------|----------|--------|
| Sistema de archivos | **ext4** | Maduro, con journaling, buenas herramientas de recuperación y buen rendimiento con muchos archivos pequeños en HDD |
| Tabla de particiones | **GPT** | Preferible a MBR en discos grandes (>2 TB obligatorio, recomendable desde 1 TB) |
| Punto de montaje | `/mnt/datos` | Evita conflictos con el automontaje del escritorio en `/run/media/...` |

### Alternativas

- **Btrfs**: detecta corrupción con checksums, pero en un solo disco no la repara; más lento en HDD con muchos archivos pequeños. Útil si se quieren snapshots o compresión.
- **ZFS**: excelente integridad, pero excesivo para un solo disco externo y poca RAM.
- **XFS**: robusto y rápido, pero no se puede reducir y la recuperación es menos amigable.
- **exFAT / NTFS**: solo si hace falta usar el disco en Windows. exFAT no tiene journal y es el más propenso a corrupción.

---

## 2. Crear la partición (KDE Partition Manager)

| Campo | Valor |
|-------|-------|
| Partition type | Primary |
| File system | ext4 |
| Label | `datos` (o el nombre que quieras) |
| Free space before / after | 0 MiB |
| Size | Todo el disco |
| Permissions | Everyone |

Pulsar **Advanced >>** para comprobar que la tabla sea **GPT**.

> Los cambios no se aplican hasta pulsar **Apply** (marca verde) en la barra superior.

### Liberar el espacio reservado (~5 %)

Por defecto ext4 reserva el 5 % para root, algo innecesario en un disco de datos. Con el disco **desmontado**:

```bash
sudo tune2fs -m 0 /dev/sdX1
```

Comprobar el nombre correcto con `lsblk` y **no confundirlo con el disco del sistema**.

---

## 3. Montaje automático en cada arranque

### 3.1 Obtener el UUID

```bash
lsblk -f
```

Buscar la partición ext4 con la etiqueta elegida y copiar su UUID.

### 3.2 Crear el punto de montaje

```bash
sudo mkdir -p /mnt/datos
```

### 3.3 Respaldar y editar fstab

```bash
sudo cp /etc/fstab /etc/fstab.bak
sudo nano /etc/fstab
```

Añadir al final (cambiando el UUID):

```
UUID=tu-uuid-aqui  /mnt/datos  ext4  defaults,nofail,x-systemd.device-timeout=30  0  2
```

| Opción | Para qué sirve |
|--------|----------------|
| `nofail` | Si el disco no está conectado, el sistema arranca igual en vez de caer en modo emergencia. **Imprescindible en discos externos** |
| `x-systemd.device-timeout=30` | Espera hasta 30 s a que el HDD arranque y aparezca |
| `0 2` | Sin dump; `fsck` en el arranque después de la raíz |

### 3.4 Probar sin reiniciar

```bash
sudo umount /dev/sdX1
sudo systemctl daemon-reload
sudo mount -a
findmnt /mnt/datos
```

Si `mount -a` da error, **corregir fstab antes de reiniciar**. Para deshacer los cambios:

```bash
sudo cp /etc/fstab.bak /etc/fstab
```

### 3.5 Dar permisos al usuario (una sola vez)

```bash
sudo chown $USER:$USER /mnt/datos
```

---

## 4. Revisar la salud del disco con smartctl

Requiere el paquete `smartmontools`.

### 4.1 Comandos

```bash
# Información básica y capacidades SMART del disco
sudo smartctl -i /dev/sdX

# Veredicto general de salud (PASSED / FAILED)
sudo smartctl -H /dev/sdX

# Informe completo: atributos, registro de errores, autotests
sudo smartctl -a /dev/sdX

# Solo la tabla de atributos
sudo smartctl -A /dev/sdX

# Lanzar test corto (~2 min)
sudo smartctl -t short /dev/sdX

# Lanzar test largo (varias horas, revisa toda la superficie)
sudo smartctl -t long /dev/sdX

# Ver resultados de los autotests
sudo smartctl -l selftest /dev/sdX

# Ver registro de errores
sudo smartctl -l error /dev/sdX

# Cancelar un test en curso
sudo smartctl -X /dev/sdX
```

Los tests se ejecutan dentro del propio disco en segundo plano: se pueden usar mientras tanto, aunque tardan más. Hay que dejar el disco conectado y alimentado hasta que terminen.

### 4.2 Discos externos USB

Si aparece `Unknown USB bridge` o no se muestran atributos, el adaptador USB no pasa los comandos SMART. Probar con:

```bash
sudo smartctl -a -d sat /dev/sdX
```

Si aun así no funciona, es una limitación de la carcasa; solo se podría ver conectando el disco por SATA directo.

### 4.3 Qué mirar en el output

**Veredicto general**

```
SMART overall-health self-assessment test result: PASSED
```

Debe decir **PASSED**. Aun así, no garantiza que el disco esté sano: muchos fallan sin que esto cambie.

**Atributos críticos.** Mirar la columna **RAW_VALUE** (el último número). Deben estar en **0**:

| ID | Atributo | Qué significa |
|----|----------|---------------|
| 5 | `Reallocated_Sector_Ct` | Sectores dañados ya reasignados. Si va subiendo, cambiar el disco |
| 197 | `Current_Pending_Sector` | Sectores inestables pendientes de reasignar. El más preocupante |
| 198 | `Offline_Uncorrectable` | Sectores que no se pudieron leer ni corregir |
| 187 | `Reported_Uncorrect` | Errores de lectura no corregibles (no todos los discos lo tienen) |
| 10 | `Spin_Retry_Count` | Reintentos para arrancar el motor |

Si alguno es distinto de 0, hacer copia de seguridad cuanto antes. Si crece con el tiempo, el disco está fallando.

**Otros atributos útiles**

- `UDMA_CRC_Error_Count` (199): errores de comunicación, casi siempre por un cable USB defectuoso. Si sube, cambiar el cable.
- `Temperature_Celsius` (194): normal entre 25 y 45 °C; por encima de 50-55 °C de forma sostenida es mala señal.
- `Power_On_Hours` (9): horas de uso. Orientativo: un HDD con más de 30.000-40.000 horas ya tiene mucha vida a cuestas.

**Columnas VALUE / WORST / THRESH.** Son valores normalizados que bajan con el desgaste. Lo importante es que VALUE no se acerque a THRESH y que `WHEN_FAILED` muestre `-`. Si aparece `FAILING_NOW` o `In_the_past`, hay un problema.

> Los números enormes en `Raw_Read_Error_Rate` o `Seek_Error_Rate` son normales en muchos discos (sobre todo Seagate): el raw es un valor empaquetado y no indica errores reales.

**Registro de errores**

```
No Errors Logged
```

Si lista errores, revisar las horas de uso para saber si son recientes.

**Autotests.** Todos deberían terminar en `Completed without error`. Si aparece `Completed: read failure`, el disco tiene sectores malos.

---

## 5. Hábitos contra la corrupción

1. **Expulsar siempre el disco** antes de desconectarlo (`umount` o "Extraer de forma segura"). Es la causa nº 1 de corrupción en discos externos.
2. **Hacer copias de seguridad.** Ningún sistema de archivos sustituye a un backup en otro disco o en la nube.
3. **Revisar SMART periódicamente** (sección 4), por ejemplo un test corto al mes y uno largo cada pocos meses.
4. **Alimentación estable**: buen cable USB, puertos USB 3.0 traseros, sin hubs sin alimentación externa.
5. **Pasar `fsck` de vez en cuando**, con el disco desmontado:
   ```bash
   sudo e2fsck -f /dev/sdX1
   ```

---

## 6. Chuleta rápida

```bash
lsblk -f                              # ver discos, UUID y etiquetas
sudo tune2fs -m 0 /dev/sdX1           # quitar el espacio reservado
sudo mount -a                         # probar fstab
findmnt /mnt/datos                    # verificar el montaje
sudo chown $USER:$USER /mnt/datos     # permisos al usuario
sudo umount /mnt/datos                # desmontar antes de desconectar
sudo e2fsck -f /dev/sdX1              # revisar el sistema de archivos
sudo smartctl -H /dev/sdX             # veredicto de salud
sudo smartctl -a /dev/sdX             # informe SMART completo
sudo smartctl -t short /dev/sdX       # test corto
sudo smartctl -t long /dev/sdX        # test largo
sudo smartctl -l selftest /dev/sdX    # resultados de los tests
sudo smartctl -a -d sat /dev/sdX      # para adaptadores USB problemáticos
```

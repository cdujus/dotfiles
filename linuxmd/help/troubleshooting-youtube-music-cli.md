# Diagnóstico: youtube-music-cli + mpv + yt-dlp + cookies

Guía para cuando la reproducción falla (se queda en `0:00 / 0:00`, error 403, error 413...).

## Setup que funcionó (referencia)

- yt-dlp 2026.10.26, mpv 0.41.0, deno instalado
- `youtube-music-cli` lanza mpv en modo `--idle=yes` con socket IPC y le carga las URLs por el socket. Por eso **la configuración de `~/.config/mpv/mpv.conf` se aplica a la app**.
- Cookies en `~/cookies-min.txt` (formato Netscape, ~2,4 KB, 20 líneas)

Líneas que arreglaron el 403 en `~/.config/mpv/mpv.conf`:

```
ytdl-format=bestaudio[protocol^=m3u8]/bestaudio
ytdl-raw-options=cookies=/home/TU_USUARIO/cookies-min.txt
```

> Cambia `TU_USUARIO` por el usuario real. No se probó cada línea por separado; lo más probable es que la que arregla el 403 sea `ytdl-format` (HLS en vez de URL directa), pero es una hipótesis.

---

## Síntoma 1: la app se queda en `0:00 / 0:00`

La app usa `--really-quiet`, así que no muestra errores. Reproduce el fallo desde la terminal para verlo:

```
mpv --no-video "https://youtu.be/VIDEO_ID"
```

Según lo que salga:

| Salida | Causa probable | Ir a |
|---|---|---|
| `HTTP error 403 Forbidden` en googlevideo | ffmpeg no puede abrir la URL directa | Síntoma 2 |
| `Requested format is not available` | falta runtime JS o cliente incorrecto | Síntoma 3 |
| `Sign in to confirm you're not a bot` | cookies caducadas o ausentes | Síntoma 4 |
| No reproduce y no hay error | `mpv.conf` incorrecto o yt-dlp antiguo | Revisar versiones |

---

## Síntoma 2: `HTTP error 403 Forbidden` en `googlevideo.com/videoplayback`

Lo que se observó:

- `yt-dlp -f ba URL` **descarga bien**
- `yt-dlp ... -o - | mpv --no-video -` **reproduce bien**
- `mpv URL` y `curl` sobre la URL directa dan **403**, con y sin cookies, con varios clientes (`TVHTML5`, `ANDROID_VR`)
- No era IPv6, ni User-Agent, ni versiones antiguas

### Solución que funcionó

En `~/.config/mpv/mpv.conf`:

```
ytdl-format=bestaudio[protocol^=m3u8]/bestaudio
```

Si el vídeo no ofrece audio HLS, caerá al formato normal y puede seguir dando 403.

### Plan B (reproducción manual)

Que yt-dlp descargue y mpv solo reproduzca:

```
yt-dlp --cookies ~/cookies-min.txt -f ba -o - "URL" | mpv --no-video -
```

### Pruebas para aislar el fallo

```
# 1. ¿Descarga yt-dlp?
yt-dlp --cookies ~/cookies-min.txt -f ba -o "test.%(ext)s" "URL"

# 2. ¿Reproduce mpv solo?
mpv --no-video "URL"

# 3. ¿Reproduce con cookies?
mpv --no-video --ytdl-raw-options=cookies=$HOME/cookies-min.txt "URL"

# Limpieza
rm -f test.*
```

Si 1 funciona y 2/3 dan 403, es el mismo problema: usar la solución de HLS o el pipe.

---

## Síntoma 3: `Requested format is not available` / no salen formatos

Causa habitual: falta un runtime de JavaScript.

```
yt-dlp -v -F "URL" 2>&1 | grep -i -E "js|deno|node|warning"
```

- Instala **deno** (recomendado) o asegúrate de que `node` esté en el PATH.
- En un yt-dlp que funciona se ve: `[jsc:deno] Solving JS challenges using deno`.
- Actualiza yt-dlp: `yt-dlp -U` (o con tu gestor de paquetes).

Forzar clientes concretos con `player_client=web_safari` **no funcionó** en este caso (no devolvió formatos). No hace falta tocarlo.

---

## Síntoma 4: error 413 (`Payload Too Large`)

```
Request to https://www.youtube.com/youtubei/v1/browse ... failed with status code 413
```

Causa: la cabecera `Cookie` es demasiado grande. En este caso el export pesaba **127 KB** (134 líneas) por unas pocas cookies gigantes. Un export normal pesa 2-6 KB.

### Diagnóstico

```
wc -c cookies.txt
wc -l cookies.txt
awk -F'\t' '{print length($0), $6}' cookies.txt | sort -rn | head
```

### Solución: quedarse solo con las cookies esenciales

```
grep -P '\t(SID|HSID|SSID|APISID|SAPISID|__Secure-[13]PSID|__Secure-[13]PAPISID|__Secure-[13]PSIDTS|__Secure-[13]PSIDCC|LOGIN_INFO|SIDCC|PREF|VISITOR_INFO1_LIVE|VISITOR_PRIVACY_METADATA|YSC)\t' cookies.txt > cookies-min.txt
sed -i '1i # Netscape HTTP Cookie File' cookies-min.txt
wc -c cookies-min.txt
head -1 cookies-min.txt
```

Si sigue pesando mucho, quita las que se regeneran solas:

```
grep -v -P '\t(SIDCC|__Secure-[13]PSIDCC)\t' cookies-min.txt > cookies-min2.txt
```

---

## Síntoma 5: las cookies dejan de funcionar (401, 403, pide login, "confirm you're not a bot")

La sesión se rotó. Regenera el export:

1. Abre una **ventana privada/incógnito**.
2. Inicia sesión en YouTube.
3. En esa misma pestaña, ve a `youtube.com/robots.txt`.
4. Exporta con la extensión (Netscape, solo el sitio actual; no "Export All").
5. **Cierra la ventana privada** sin navegar más.
6. Aplica el filtro `grep` del Síntoma 4.

No abras YouTube con esa cuenta en el navegador mientras uses las cookies, porque las rota.

Alternativa sin extensión:

```
yt-dlp --cookies-from-browser firefox --cookies cookies.txt "URL"
```

---

## Checklist rápido (en orden)

1. `yt-dlp --version` y `mpv --version | head -1` → actualizar yt-dlp si es antiguo.
2. `deno --version` → que exista.
3. `wc -c ~/cookies-min.txt` → debe pesar unos pocos KB.
4. `head -1 ~/cookies-min.txt` → `# Netscape HTTP Cookie File`.
5. `grep ytdl ~/.config/mpv/mpv.conf` → líneas presentes y con la ruta real.
6. `mpv --no-video "URL"` desde la terminal → leer el error real.
7. `yt-dlp --cookies ~/cookies-min.txt -f ba -o - "URL" | mpv --no-video -` → si esto funciona y lo anterior no, es el 403 de ffmpeg (Síntoma 2).

---

## Cómo ver qué hace la app con mpv

La app oculta los errores y carga las URLs por IPC. Para ver con qué argumentos lanza mpv, crea un wrapper temporal:

```
mkdir -p ~/.local/bin
cat > ~/.local/bin/mpv <<'EOF'
#!/bin/sh
echo "$(date) $@" >> /tmp/mpv-args.log
exec /usr/bin/mpv "$@"
EOF
chmod +x ~/.local/bin/mpv
which mpv    # debe salir ~/.local/bin/mpv
```

Abre la app, reproduce algo y mira `cat /tmp/mpv-args.log`. **Bórralo al terminar:**

```
rm -f ~/.local/bin/mpv /tmp/mpv-args.log
```

---

## Seguridad

- `cookies-min.txt` es un acceso a tu cuenta de Google. No lo compartas ni lo subas a ningún sitio.
- Permisos restringidos: `chmod 600 ~/cookies-min.txt`
- Si dejas de usarlo, bórralo o cierra sesión para invalidar la sesión.
- Usa extensiones de exportación de cookies open source y que procesen en local.

---

## Si nada funciona

Abre un issue en el repositorio de `youtube-music-cli` con:

- Versiones de yt-dlp, mpv y deno
- `yt-dlp -f ba` descarga bien y el pipe a mpv reproduce
- `mpv URL` da 403 en googlevideo
- La app lanza mpv en modo `--idle=yes` con IPC y carga las URLs por socket
- Qué opciones de `mpv.conf` probaste

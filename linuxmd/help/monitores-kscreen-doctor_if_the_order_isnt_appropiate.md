# Orden de monitores con kscreen-doctor

Leer con:  `glow -p monitores-kscreen-doctor.md`

---

## Comando que funciono

```bash
kscreen-doctor output.DP-1.position.0,0 output.HDMI-A-1.position.1920,0
```

Resultado:

- `DP-1` (AOC 24G42E) queda a la izquierda, en la posicion 0,0
- `HDMI-A-1` (BenQ GW2470) queda a la derecha, en la posicion 1920,0

Las posiciones son en pixeles. Como ambas pantallas son 1920x1080,
la de la derecha empieza en x=1920.

---

## Ver el estado actual

```bash
kscreen-doctor -o
```

Mira la linea `Geometry:` de cada salida (`x,y ancho x alto`).

---

## Si hay que invertirlas otra vez

Intercambia las posiciones:

```bash
kscreen-doctor output.HDMI-A-1.position.0,0 output.DP-1.position.1920,0
```

---

## Si no se guarda tras reiniciar

Vuelve a ejecutar el comando de arriba. Si pasa siempre, guarda
la orden en un script:

```bash
mkdir -p ~/.local/bin
nano ~/.local/bin/monitores.sh
```

Contenido:

```bash
#!/bin/bash
kscreen-doctor output.DP-1.position.0,0 output.HDMI-A-1.position.1920,0
```

Dale permisos:

```bash
chmod +x ~/.local/bin/monitores.sh
```

Para que se ejecute al iniciar sesion, anadelo en
Configuracion del sistema > Inicio y apagado > Inicio automatico >
Anadir > Anadir script de inicio de sesion.

---

## Resetear la configuracion de pantallas

Si algo queda raro, mueve el archivo de configuracion de KWin:

```bash
mv ~/.config/kwinoutputconfig.json ~/.config/kwinoutputconfig.json.bak
```

Cierra sesion y vuelve a entrar.

---

## Nota sobre los nombres de salida

Con NVIDIA en Wayland los nombres (`DP-1`, `HDMI-A-1`) pueden
cambiar si cambias de puerto o de cable. Comprueba siempre con
`kscreen-doctor -o` antes de aplicar.

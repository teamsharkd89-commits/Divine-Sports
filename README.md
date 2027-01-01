# Divine Sports (nombre provisional)

Un "Wii Sports" propio: la PC muestra el juego y el teléfono funciona como
control con giroscopio y acelerómetro, sin descargar ninguna app.

## Prototipo del control (v0.1)

- `index.html` sin parámetros = pantalla de la PC. Crea una sala y muestra un QR.
- El QR abre `index.html?control=1&room=XXXXXX` en el teléfono.
- PC y teléfono se conectan directo por WebRTC (PeerJS solo hace el enlace
  inicial). Los datos de sensores viajan entre los dos aparatos.
- La pantalla de la PC muestra una raqueta que sigue al teléfono, objetivos
  para probar puntería con el botón A, detección de swing con fuerza,
  vibración, calibración, sensibilidad e inversión de ejes.
- Respaldo táctil en el teléfono por si los sensores no están disponibles.

## Cómo probar

1. Abrir la página en la PC.
2. Escanear el QR con el teléfono.
3. En el teléfono: **Activar sensores**, apuntar al centro de la pantalla
   de la PC y picar **Calibrar**.
4. Mover el teléfono, picar A sobre los objetivos y hacer swings.

## Siguiente paso según la prueba

Si el control se siente bien: bolos como primer juego completo.
Si se siente mal: ajustar sensibilidad/suavizado o pasar el control a una
app Android nativa.

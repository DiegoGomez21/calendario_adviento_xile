# Calendario de adviento

Página web de un solo archivo (`index.html`) con 24 casillas que se desbloquean del 1 al 24 de diciembre.

## Personalizar

Abre `index.html` y busca el bloque `CONFIG` al inicio del `<script>`:

- `para`: cómo la llamas. Aparece bajo el título.
- `firma`: cómo cierras cada mensaje.
- `dias`: 24 entradas en orden (la primera es el 1 de diciembre). Cada una tiene `t` (mensaje, razon, plan, cancion, reto, vale), `title` y `text`.

## Probarlo

Abre `index.html` en el navegador. Agrega `#prueba` al final de la dirección para desbloquear todas las casillas sin esperar a diciembre.

## Publicarlo

Es un sitio estático. Sirve en GitHub Pages (Settings > Pages > rama `main`, carpeta raíz) o en cualquier hosting de archivos.

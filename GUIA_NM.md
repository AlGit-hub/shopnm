# Cómo actualizar el catálogo de NM Shop

## Configuración (una sola vez)
1. Sube `productos.csv` a Google Sheets (Archivo → Importar). Esa hoja será el inventario.
2. Columnas (no cambies los nombres): nombre | precio | talla | temporada | descripcion | foto | disponible
3. Archivo → Compartir → Publicar en la web → elige la hoja y formato **CSV** → Publicar. Copia el enlace.
4. En `index.html`, pega ese enlace en `sheetUrl: ""` (dentro de CONFIG) y vuelve a publicar en Netlify.

## Día a día (sin tocar código)
- **Blusa nueva:** agrega una fila. La página se actualiza sola (puede tardar unos minutos).
- **Talla / temporada nueva:** escribe el nombre en la columna; el filtro aparece solo.
- **Agotada:** en `disponible` escribe AGOTADA (se ve con etiqueta). Para ocultarla escribe OCULTO. Disponible: SI.
- **Fotos:** sube la foto a Google Drive → Compartir → "Cualquiera con el enlace" → pega el enlace en `foto`.
  Fotos verticales (3:4), idealmente menos de 500 KB.

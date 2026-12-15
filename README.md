# Top 8 turismo internacional: México frente a los principales destinos

Visualizador estático (HTML + Chart.js) que compara a México con los 8 principales destinos por llegadas de turistas internacionales: Francia, España, Estados Unidos, China, Italia, Türkiye, México y Reino Unido.

## Contenido
- `index.html`: el visualizador (resumen de México, evolución, ranking y brecha vs México, matriz comparativa, composición de flujos, cobertura de datos).
- `data.js`: datos seleccionados y transformados que usa la página.
- `data/top8_un_tourism_long.csv`: todos los registros de las 8 bases en formato largo.
- `vendor/chart.umd.min.js`: Chart.js 4.6.3 (incluido para no depender de un CDN).

## Fuente
ONU Turismo (UN Tourism), estadísticas de turismo, descarga por país (hoja «Data»). Datos 1995–2024.

## Publicar en GitHub Pages
Settings → Pages → Source: «Deploy from a branch» → rama `main`, carpeta `/ (root)`.

## Ver localmente
`python3 -m http.server` en esta carpeta y abrir http://localhost:8000

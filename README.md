# Leicester City 2015/16 - ¿Suerte o modelo?

Análisis de datos de la Premier League 2015/16 con StatsBomb Open Data.

¿El Leicester ganó la liga por suerte o porque tenía un modelo de juego superior?

## Pregunta

¿Fue la mayor sorpresa de la historia del fútbol una casualidad, o había un modelo detrás?

## Datos

- Fuente: StatsBomb Open Data
- Temporada: Premier League 2015/16
- Partidos analizados: 380
- Equipos: 20
- Métricas: 12

## Resultados principales

- Mejor xG / 90min de la liga: 1,74
- Mejor xG / tiro y mejor eficacia de conversión
- xG total ~66, goles de tiro: 67
- Solo 3 derrotas en 38 partidos
- 64 de 78 puntos contra equipos que no eran Big Six

Conclusión: No era suerte. Era selección de tiro, contraataque y un XI tipo muy claro en 4-4-2.

## Archivos

- `leicester_analisis.ipynb` - Notebook con todo el código y el análisis
- `Leicester_City_2015-16_Informe.pdf` - Informe completo de 10 páginas
- `leicester_final.png` - Figura 1: Comparativa de métricas
- `leicester_scatter_xg.png` - Figura 2: Leicester vs Big Six
- `once_tipo.png` - Figura 3: XI tipo 4-4-2

## Cómo reproducirlo

1. Abrir `leicester_analisis.ipynb` en Google Colab
2. Ejecutar todas las celdas
3. Se generan las 3 figuras y los resultados

## Herramientas

Python, pandas, matplotlib, StatsBomb Open Data, Google Colab

# Leicester City 2015/16 — ¿Suerte o modelo?

Análisis con datos de la temporada histórica del Leicester City campeón de la Premier League 2015/16.

¿Fue suerte o había un modelo detrás? Este proyecto lo responde con datos de StatsBomb Open Data.

## Qué genera

Al ejecutar el script genera 4 archivos:

- `leicester_final.png` — Figura 1: Ranking Percentil vs resto de la liga
- `leicester_scatter_xg.png` — Figura 2: Leicester vs Big Six, xG creado vs xGA
- `once_tipo.png` — Figura 3: XI tipo más repetido, sistema 4-4-2
- `Leicester_City_2015-16_Informe.pdf` — Informe completo de 10 páginas

## Cómo usarlo

### 1. Instalar dependencias

    pip install -r requirements.txt

### 2. Ejecutar

    python main.py

En Google Colab, pega todo el código en una sola celda y ejecútalo. La primera vez tarda un rato porque descarga los 380 partidos.

## Cómo funciona

1. Descarga los eventos de los 380 partidos de la Premier League 2015/16 desde StatsBomb
2. Guarda los datos en `events_1516.parquet` y `matches_1516.parquet` para que la segunda vez sea casi instantánea
3. Calcula 12 métricas por equipo: xG / tiro, xG /90, xGD /90, eficacia, goles a la contra, xA /90, pases completados /90, pases en profundidad %, diferencia goles a balón parado, PPDA, recuperaciones en campo rival /90 y Field Tilt
4. Calcula el percentil de cada métrica frente a los otros 19 equipos
5. Dibuja las 3 figuras y monta el PDF de 10 páginas

## Datos

- Fuente: StatsBomb Open Data, Premier League 2015/16
- Competición: Premier League, ID 2 en StatsBomb
- Temporada: 2015/16, ID 27 en StatsBomb

## Notas

- La primera ejecución descarga datos y puede tardar varios minutos.
- Si falla internet y ya tienes los `.parquet` guardados, usa esos.
- El PDF usa la fuente Anton si la puede descargar, si no usa Helvetica-Bold.

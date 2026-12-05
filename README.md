# Empleabilidad-informatica-chile | 1er proyecto personal
# Titulados de informática en Chile (2025)

¿Cuántos se titulan en informática, en qué tipo de institución y región, y cuánto tardan respecto de la duración oficial de su carrera?

## Datos
- **Fuente:** Titulados en Educación Superior 2025, SIES, Mineduc (datosabiertos.mineduc.cl).
- **Archivo:** [nombre exacto del CSV] — descargado el [fecha de descarga].
- Cada fila es un titulado. Los CSV originales no se versionan (pesan ~175 MB).

## Método
1. Filtro de la subárea CINE-F 97 "Informática": 16.306 titulados.
2. Solo pregrado (se excluyen postítulos, magísteres y doctorados): 12.593.
3. Se descartan titulados sin año de ingreso válido o con tiempos fuera de 0–15 años: 12.037.
4. Nombres de carrera unificados (ej. "Ingeniería Civil Informática" = "Ingeniería Civil en Informática").
5. Duración real = año de titulación − año de ingreso original (error de ±1 año).

## Hallazgos
- Institutos profesionales: 62,8% de los titulados; universidades, 24,4%; CFT, 12,8%.
- Región Metropolitana: 64,3% de los titulados.
- La brecha mediana entre duración real y oficial es de 0 a 0,5 años en las carreras más grandes.
- Duoc UC: 3.472 titulados (~29%). Sede San Joaquín: 324.
- Quienes entran por continuidad de estudios tardan una mediana de 6 años desde su primer ingreso, de los cuales unos 2 corresponden a la carrera de continuidad.

## Limitaciones
- Una sola cohorte (2025); solo incluye titulados, no desertores.
- Las duraciones negativas pueden deberse a convalidaciones (hipótesis).
- No incluye ingresos ni empleabilidad (MiFuturo estaba fuera de servicio al momento del análisis).

## Cómo ejecutarlo
1. Descarga el CSV desde datosabiertos.mineduc.cl y colócalo en `data/raw/`.
2. Abre `notebooks/analisis.ipynb` en Google Colab y ejecútalo.

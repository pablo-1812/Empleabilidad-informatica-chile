# Empleabilidad-informatica-chile | 1er proyecto personal
# Titulados de informática en Chile (2025)

¿Cuántas personas se titulan en informática en Chile, en qué tipo de institución y región, y cuánto tardan respecto de la duración oficial de su carrera?

Proyecto de análisis exploratorio con datos abiertos del Estado, hecho en Python (pandas, matplotlib, seaborn) sobre Google Colab.

## Datos

- **Fuente:** Titulados en Educación Superior 2025, Servicio de Información de Educación Superior (SIES), Ministerio de Educación de Chile. Portal: https://datosabiertos.mineduc.cl/
- **Archivo:** 20260817_Titulados_Ed_Superior_2025_WEB.csv
- **Fecha de descarga:** 5 de diciembre de 2026
- **Formato:** CSV separado por punto y coma, UTF-8. Cada fila es un titulado (con identificador anonimizado).
- Los CSV originales **no se incluyen en este repositorio** (pesan cerca de 175 MB y son registros por persona). Para reproducir el análisis hay que descargarlos desde el portal.
- Por privacidad, las columnas `mrun` y `fec_nac_alu` no se publican ni se usan en las tablas de resultados.

## Método

1. Filtro de la subárea CINE-F 97 "Informática": 16.306 titulados.
2. Solo pregrado (se excluyen postítulos, magísteres y doctorados): 12.593 titulados.
3. Se descartan los titulados sin año de ingreso válido o con tiempos fuera del rango de 0 a 15 años: quedan 12.037.
4. Nombres de carrera unificados (por ejemplo, "Ingeniería Civil Informática" e "Ingeniería Civil en Informática" se tratan como una sola).
5. Duración real = año de titulación menos año de ingreso a la carrera original (aproximación con error de ±1 año, porque se usan años enteros).
6. Duración oficial = semestres de la carrera divididos por 2.

## Hallazgos

- **Tipo de institución:** los institutos profesionales concentran el 62,8% de los titulados; las universidades, el 24,4%; y los centros de formación técnica, el 12,8%.
- **Región:** la Región Metropolitana reúne el 64,3% de los titulados, seguida de Valparaíso (1.071) y Biobío (800).
- **Jornada:** 58,1% diurna, 23,2% vespertina y 18,6% a distancia. El 81% es presencial.
- **Duración real vs. oficial:** en las carreras más grandes, la brecha mediana va de 0 a 0,5 años. Ingeniería en Informática (3.582 titulados en plan regular) tiene brecha mediana de 0.
- **Tiempo para titularse:** en plan regular, la mediana es de 4 años desde el ingreso.
- **Continuidad de estudios:** quienes se titulan por el plan "Plan Regular de Continuidad" (406 titulados) tardan una mediana de 6 años desde su primer ingreso. De ellos, la mediana de años en la carrera de continuidad es 2, y la de años entre el primer ingreso y el inicio de la continuidad es 3.
- **Duoc UC:** 3.472 titulados de informática de pregrado (cerca del 29% del total). En la sede San Joaquín hay 324, todos en plan regular.

## Limitaciones

- Es una sola cohorte (2025) y solo incluye a quienes se titularon: no se observa a quienes abandonaron, así que no mide cuánto tarda una persona promedio que ingresa a estudiar.
- Las brechas negativas de algunas carreras (por ejemplo, ciberseguridad e informática biomédica) podrían deberse a convalidaciones o estudios previos. La base no permite confirmarlo.
- La muestra de una sola sede (San Joaquín, 324 titulados) es pequeña y solo es descriptiva.
- No incluye ingresos ni empleabilidad (esas cifras están en MiFuturo, que estaba fuera de servicio al momento del análisis).

## Cómo ejecutarlo

1. Descarga el CSV de Titulados 2025 desde https://datosabiertos.mineduc.cl/ y súbelo a tu Google Drive.
2. Abre `notebooks/analisis.ipynb` en Google Colab.
3. Ajusta la variable `ruta` con la ubicación de tu archivo y ejecuta las celdas en orden.

## Estructura del repositorio

```
README.md
notebooks/
    analisis.ipynb
requirements.txt
```

## Próximos pasos

- Agregar ingresos y empleabilidad desde MiFuturo cuando el sitio vuelva a estar disponible.
- Sumar años anteriores (2007 a 2024) para ver la evolución en el tiempo.

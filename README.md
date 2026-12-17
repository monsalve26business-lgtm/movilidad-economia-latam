# Movilidad urbana y productividad económica en ciudades de Latinoamérica

## Descripción
Análisis de cómo se relaciona la congestión vehicular con el PIB per cápita en las principales ciudades latinoamericanas, para orientar en qué ciudades conviene invertir en infraestructura de transporte. Combina datos de **TomTom Traffic Index** (tráfico) y **OECD Cities** (economía).

**Pregunta central:** ¿qué relación existe entre la movilidad urbana (congestión, tiempos de viaje) y la productividad económica (PIB per cápita)?

## Datos
- `tomtom_traffic.csv`: más de 1 millón de registros de tráfico (retraso por congestión, índice de tráfico, longitud y cantidad de atascos, tiempos de viaje por 10 km).
- `oecd_city_economy.csv`: PIB per cápita, desempleo, población y PM2.5 por ciudad y año.

**Cobertura del análisis:** año 2024, 15 ciudades de 7 países (Brasil, Argentina, Colombia, Perú, México, Uruguay y Chile).

## Metodología
1. **Exploración:** `.info()` y `.head()` de ambos datasets para detectar columnas con tipo incorrecto.
2. **Limpieza:** nombres de columnas en `snake_case`; fechas a `datetime` con `errors='coerce'`; en economía, conversión a `float` de columnas con puntos de miles, comas decimales y símbolo `%`; creación de la columna `population`.
3. **Filtrado** del año 2024 (`.dt.year`).
4. **Agregación** del tráfico por ciudad, país y año (promedio con `.agg()`).
5. **Unión INNER** de tráfico y economía por ciudad y año, para quedarse solo con las ciudades presentes en ambas fuentes.
6. **Visualización:** boxplot de `jams_delay`, histograma del PIB per cápita y gráfico de barras comparativo de congestión y PIB por ciudad.
7. **Exportación** del dataset limpio: `ladb_mobility_economy_2024_clean.csv`.

## Hallazgos
- **No hay una relación clara entre PIB per cápita y congestión.** Montevideo tiene el PIB más alto y casi no tiene congestión; Ciudad de México tiene la mayor congestión con un PIB alto.
- São Paulo, Bogotá y Lima combinan congestión importante con un PIB medio, lo que sugiere que la congestión depende de otros factores, como el tamaño de la ciudad.
- Ciudad de México es un valor atípico que sube el promedio de congestión. En el promedio de 2024 es la ciudad con mayor retraso por congestión (≈2,833) de las ciudades del conjunto completo, por delante de Tokio, Nueva York y Londres.
- Calidad de datos: el PIB per cápita de Santiago (≈2,277) se ve muy bajo frente al resto y es un candidato a error en la fuente, por validar.

## Recomendación
Entre Bogotá, Lima y Buenos Aires, **Bogotá** parece la ciudad más prioritaria: tiene un retraso por congestión de ≈1,142 (el tercero más alto de las 15 ciudades) y un PIB per cápita de 11,442, por debajo del promedio de ≈13,254. Es una conclusión preliminar: con 15 ciudades no es posible calcular una correlación robusta por ciudad. Se recomienda validar las fuentes y repetir el análisis con más ciudades y años antes de decidir una inversión.

## Herramientas
Python: pandas, numpy, seaborn y matplotlib. Proyecto desarrollado en un notebook de Jupyter.

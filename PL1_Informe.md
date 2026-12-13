INFORME DE ESTADÍSTICA DESCRIPTIVA

# Universidad de Alcalá

Ingeniería de Computadores

Asignatura: Estadística

PRÁCTICA DE LABORATORIO 1

Informe de estadística descriptiva

Altura de los jugadores de la Liga ACB según su posición, 2016 a 2020

Temporadas 2016 a 2020

Alumno: Robert Gabriel Mataoanu Gisca

Curso: 1º GIC A

## 1. Introducción

### 1.1 Contexto

En el baloncesto, la posición que ocupa cada jugador suele relacionarse con su altura. Este informe describe las alturas registradas en la Liga ACB y compara dos grupos: exteriores (bases, escoltas y aleros) e interiores (ala-pívots y pívots). El archivo contiene datos de 2016 a 2022; el análisis se centra en las temporadas de 2016 a 2020.

### 1.2 Objetivo

El objetivo es describir las alturas registradas para jugadores de la Liga ACB entre 2016 y 2020 y comparar los resultados de exteriores e interiores.

### 1.3 Alcance

El archivo completo contiene 1.522 registros de jugadores por temporada, correspondientes a los años 2016 a 2022. También incluye una observación de 2022 sin dato de altura, que queda fuera del periodo estudiado. Para 2016 a 2020 se seleccionaron 1.035 registros: 639 exteriores y 396 interiores. Cada fila corresponde a un jugador en una temporada; por eso, quien aparece en varios años figura más de una vez. En el periodo seleccionado se encontró un registro con altura 0,00 m, correspondiente a Nedim Dedovic en 2016. Ese valor no es válido como altura y se excluyó. La muestra final queda formada por 1.034 registros: 638 exteriores y 396 interiores.

## 2. Metodología

### 2.1 Origen de los datos

Se utilizó el conjunto de datos «ACB Player Stats 2016-2022», publicado en Kaggle. El archivo all_seasons.csv recoge estadísticas de cada jugador por temporada, entre ellas la posición y la altura. Puede descargarse desde esta página:

https://www.kaggle.com/datasets/alefernandezarmas/acb-player-stats-2022

### 2.2 Herramientas

El análisis se realizó en RStudio Desktop con R versión 4.6.1. Se utilizaron funciones de R base, sin paquetes adicionales. La altura, registrada con coma decimal en el archivo CSV, se convirtió a un valor numérico expresado en metros.

### 2.3 Diseño

La variable cuantitativa estudiada es la altura de cada jugador, de tipo continuo y expresada en metros. La variable cualitativa es la posición de juego: bases, escoltas y aleros forman el grupo exterior, y ala-pívots y pívots, el interior. Cada individuo de la población corresponde a un registro de un jugador de la ACB en una temporada concreta; una misma persona puede aparecer en varias temporadas. Para el análisis se seleccionaron las alturas válidas de 2016 a 2020.

Al principio se había elegido VAL (valoración) como variable cuantitativa, pero se comprobó que esa columna pertenecía a otro conjunto de datos de Kaggle. Por ese motivo se sustituyó por ALT.ALTURA, que sí está en el archivo de la ACB. La población de referencia está formada por los registros de jugadores por temporada del archivo original; la muestra incluye los registros válidos de 2016 a 2020 descritos en el alcance.

## 3. Resultados

### 3.1 Muestras

La muestra final reúne 1.034 registros válidos: 638 exteriores y 396 interiores. Se excluyó el registro de Nedim Dedovic (2016), cuya altura figura como 0,00 m, porque no es un valor válido. Ambos grupos superan los 30 registros mínimos que establece la práctica; sus tamaños y porcentajes aparecen en la Tabla 1.

### 3.2 Medidas estadísticas

La Tabla 1 reúne el tamaño de la muestra y las medidas de tendencia central, dispersión, localización y forma para el total y para cada grupo.

**Tabla 1. Resumen de la muestra y medidas estadísticas descriptivas de la altura por grupo.**

| Medida | Total | Exteriores | Interiores |
| --- | --- | --- | --- |
| Tamaño de la muestra (n) | 1.034 | 638 | 396 |
| Porcentaje de la muestra | 100,0 % | 61,7 % | 38,3 % |
| Tendencia central |  |  |  |
| Media (m) | 1,989 | 1,935 | 2,078 |
| Mediana (m) | 2,000 | 1,930 | 2,080 |
| Moda (m) | 2,01 y 2,08 | 1,90 | 2,08 |
| Mínimo (m) | 1,75 | 1,75 | 1,96 |
| Máximo (m) | 2,21 | 2,08 | 2,21 |
| Rango (m) | 0,46 | 0,33 | 0,25 |
| Dispersión y localización |  |  |  |
| Varianza (m²) | 0,00845 | 0,00447 | 0,00227 |
| Desviación típica (m) | 0,092 | 0,067 | 0,048 |
| Coeficiente de variación (%) | 4,62 | 3,45 | 2,29 |
| Primer cuartil Q1 (m) | 1,91 | 1,88 | 2,04 |
| Tercer cuartil Q3 (m) | 2,06 | 1,99 | 2,11 |
| Rango intercuartílico RIC (m) | 0,15 | 0,11 | 0,07 |
| Forma de la distribución |  |  |  |
| Asimetría | -0,099 | -0,200 | 0,516 |
| Exceso de curtosis | -0,643 | -0,657 | -0,338 |
| Posición respecto a la media |  |  |  |
| Por debajo de la media (n) | 459 | 320 | 193 |
| Igual a la media (n) | 0 | 0 | 0 |
| Por encima de la media (n) | 575 | 318 | 203 |

Nota. Los porcentajes se calculan sobre los 1.034 registros válidos. La moda total presenta un empate entre 2,01 y 2,08 m (64 registros cada una). Las alturas y sus medidas se expresan en metros, excepto la varianza (m²), el coeficiente de variación (%) y las medidas de forma. Los recuentos por debajo, iguales o por encima de la media se calculan respecto a la media de cada grupo; en Total, se utiliza la media general.

### 3.3 Tablas de contingencia

Para comparar las alturas por grupo, se formaron intervalos de igual amplitud. La Tabla 2 presenta seis intervalos de 0,08 m y la Tabla 3 los agrupa en tres intervalos de 0,16 m. Los porcentajes se calcularon dentro de cada grupo, lo que facilita la comparación aunque sus tamaños sean distintos.

**Tabla 2. Frecuencias conjuntas de grupo e intervalo de altura, seis intervalos.**

| Intervalo (m) | Exteriores n (%) | Interiores n (%) | Total n |
| --- | --- | --- | --- |
| [1,74; 1,82] | 38 (5,96 %) | 0 (0,00 %) | 38 |
| (1,82; 1,90] | 184 (28,84 %) | 0 (0,00 %) | 184 |
| (1,90; 1,98] | 235 (36,83 %) | 2 (0,51 %) | 237 |
| (1,98; 2,06] | 174 (27,27 %) | 176 (44,44 %) | 350 |
| (2,06; 2,14] | 7 (1,10 %) | 170 (42,93 %) | 177 |
| (2,14; 2,22] | 0 (0,00 %) | 48 (12,12 %) | 48 |

Nota. Los porcentajes de exteriores suman 100 % dentro del grupo exterior; los de interiores, dentro del grupo interior. Los extremos de los intervalos se interpretan según la notación indicada.

**Tabla 3. Frecuencias conjuntas de grupo e intervalo de altura, tres intervalos.**

| Intervalo (m) | Exteriores n (%) | Interiores n (%) | Total n |
| --- | --- | --- | --- |
| [1,74; 1,90] | 222 (34,80 %) | 0 (0,00 %) | 222 |
| (1,90; 2,06] | 409 (64,11 %) | 178 (44,95 %) | 587 |
| (2,06; 2,22] | 7 (1,10 %) | 218 (55,05 %) | 225 |

Nota. Los intervalos tienen igual amplitud y cubren el recorrido observado, desde 1,75 m hasta 2,21 m.

### 3.4 Diagramas

Las Figuras 1 a 3 resumen la composición de la muestra y la distribución de las alturas. Se incluyen un gráfico de sectores, los histogramas del total y de cada grupo junto con un diagrama de cajas, y las frecuencias por intervalo.

*Figura 1. Proporción de observaciones válidas de exteriores e interiores.*

![](PL1_Figura_01.png)

*Figura 2. Histogramas de la altura del total y por grupo, junto con el diagrama de cajas según posición. Las líneas continua y discontinua marcan la media y la mediana; los rombos indican la media.*

![](PL1_Figura_02.png)

*Figura 3. Frecuencias de registros por intervalo de altura y grupo de posición.*

![](PL1_Figura_03.png)

## 4. Análisis de resultados

Los exteriores representan el 61,7 % de la muestra y los interiores, el 38,3 % (Tabla 1 y Figura 1). Como cada observación corresponde a un jugador en una temporada, una misma persona puede aparecer en más de una fila.

La diferencia principal está en la tendencia central. La media de los exteriores es 1,935 m y su mediana, 1,930 m; en los interiores son 2,078 m y 2,080 m, respectivamente. La diferencia entre las medias es de 0,143 m. En la Figura 2, tanto los histogramas como los diagramas de cajas muestran que las alturas de los interiores se sitúan en valores mayores.

Las alturas de los interiores presentan menor dispersión: su rango es de 0,25 m, frente a 0,33 m en exteriores, y su desviación típica es de 0,048 m, frente a 0,067 m. El coeficiente de variación también es menor en interiores (2,29 % frente a 3,45 %), lo que indica menos variabilidad relativa (Tabla 1 y Figura 2).

Tomando la media general, 575 registros (55,6 %) quedan por encima y 459 (44,4 %) por debajo (Tabla 1). La distribución total es casi simétrica (asimetría -0,099); en interiores la asimetría es positiva (0,516), como se aprecia en los histogramas de la Figura 2 (Tabla 1).

Las Tablas 2 y 3 y la Figura 3 comparan los grupos por intervalos. En exteriores, la frecuencia más alta se da entre 1,90 m y 1,98 m, con 235 registros (36,83 %). En interiores, el intervalo más frecuente es de 1,98 m a 2,06 m, con 176 (44,44 %), seguido del intervalo de 2,06 m a 2,14 m, con 170 (42,93 %); otros 48 registros (12,12 %) superan los 2,14 m. Al agrupar los datos en tres intervalos, el 64,11 % de los exteriores queda entre 1,90 m y 2,06 m, mientras que el 55,05 % de los interiores supera los 2,06 m. La Figura 3 muestra la concentración de exteriores en los intervalos más bajos y de interiores en los más altos.

## 5. Conclusiones

Durante las temporadas de 2016 a 2020, las alturas de los registros interiores son mayores, en promedio, que las de exteriores. La media interior es de 2,078 m, frente a 1,935 m en exteriores, una diferencia de 0,143 m. La mediana también es más alta en interiores y su variabilidad es menor (Tabla 1 y Figura 2). La Figura 3 confirma esta separación: el 55,05 % de los interiores supera los 2,06 m, frente al 1,10 % de los exteriores.

Los resultados describen los 1.034 registros válidos del periodo analizado, no a 1.034 personas diferentes, porque algunos jugadores aparecen en varias temporadas. El análisis es descriptivo: permite comparar las alturas registradas en cada grupo, pero no concluir que la posición cause las diferencias observadas.

## 6. Referencias

alefernandezarmas. (s. f.). ACB Player stats 2016-2022 [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/alefernandezarmas/acb-player-stats-2022

Hilera, J. R. (2026). Estadística: Práctica 4. Informe de estadística descriptiva [Material docente]. Universidad de Alcalá.

Universidad de Alcalá. (s. f.). PL1: Informe de estadística descriptiva [Instrucciones de laboratorio].

R Core Team. (2026). R: A language and environment for statistical computing [Software]. R Foundation for Statistical Computing. https://www.R-project.org/

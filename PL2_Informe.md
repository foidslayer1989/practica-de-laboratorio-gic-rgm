# Universidad de Alcalá

Ingeniería de Computadores

Asignatura: Estadística

## Práctica de laboratorio 2

### Informe de estadística inferencial

Diferencias de altura entre jugadores exteriores e interiores de la Liga ACB, temporadas 2016 a 2020

Temporadas 2016 a 2020

Alumno: Robert Gabriel Mataoanu Gisca

Curso: 1.º GIC A

## 1. Introducción

### 1.1 Contexto

En baloncesto, la posición de juego suele guardar relación con la altura. En este informe se comparan dos grupos de jugadores de la Liga ACB: exteriores (bases, escoltas y aleros) e interiores (ala-pívots y pívots). Los datos proceden de un archivo con registros por jugador y temporada, así que algunos nombres aparecen en más de un año.

### 1.2 Objetivo

El objetivo es comprobar si hay diferencias en la altura de los jugadores exteriores e interiores de la ACB durante las temporadas 2016 a 2020. Se comparan las medias y las medianas, y también la proporción de jugadores que miden al menos 2,03 m.

### 1.3 Alcance

El archivo completo contiene 1.522 registros y cubre las temporadas 2016 a 2022. Para este trabajo se seleccionaron las temporadas 2016 a 2020. En ese recorte quedaron 1.035 registros con una posición reconocida; uno se descartó porque la altura figuraba como 0,00 m. Para evitar contar varias veces a una misma persona, se conservó su registro válido más reciente dentro del periodo. La muestra grande quedó formada por 520 jugadores distintos: 315 exteriores y 205 interiores. Las conclusiones se limitan a esos datos y años.

## 2. Metodología

### 2.1 Poblaciones y propiedad estudiada

Las poblaciones de interés son los jugadores exteriores y los interiores que aparecen en la base de la ACB durante 2016-2020. La propiedad estudiada es la altura, expresada en metros. Para comparar proporciones se consideró jugador alto a quien tiene una altura registrada igual o superior a 2,03 m. Con este umbral hay al menos cinco observaciones en cada categoría de ambos grupos: 23 exteriores y 183 interiores miden 2,03 m o más; 292 exteriores y 22 interiores quedan por debajo. Se cumplen así las condiciones usadas para la aproximación normal del intervalo de Wald.

### 2.2 Muestras y origen de los datos

Se utilizó el mismo archivo all_seasons.csv que en la PL1, obtenido del conjunto “ACB player stats 2022” de Kaggle. Tras seleccionar los años y retirar la altura no válida, se dejó una sola fila por jugador, usando la de su última temporada disponible en el periodo. La muestra grande contiene 315 exteriores y 205 interiores. A partir de ella se seleccionaron al azar 20 jugadores de cada grupo para formar las muestras pequeñas. Los archivos con ambas muestras se incluyen en la carpeta del proyecto.

La observación descartada corresponde a Nedim Dedovic en 2016, cuya altura estaba registrada como 0,00 m. No se modificaron las demás alturas.

**Tabla 1. Resumen de las muestras utilizadas**

| Medida | Exterior grande | Interior grande | Exterior pequeña | Interior pequeña |
| --- | --- | --- | --- | --- |
| Tamaño de muestra | 315 jugadores | 205 jugadores | 20 jugadores | 20 jugadores |
| Media (m) | 1,9319 | 2,0765 | 1,9240 | 2,0965 |
| Mediana (m) | 1,93 | 2,08 | 1,93 | 2,09 |
| Desviación típica (m) | 0,0666 | 0,0457 | 0,0778 | 0,0444 |
| Rango (m) | 1,75–2,08 | 1,96–2,21 | 1,79–2,03 | 2,01–2,18 |

### 2.3 Normalidad de los datos

La normalidad se comprobó en las muestras pequeñas mediante histogramas, gráficos Q-Q con región del 95% y el test de Shapiro-Wilk. Con muestras grandes (más de 30 observaciones en cada grupo) se utiliza la aproximación del Teorema Central del Límite para los contrastes paramétricos.

### 2.4 Homogeneidad de las varianzas

La igualdad de varianzas se comprobó con el test de Levene aplicado a las muestras pequeñas. Este resultado determina si la comparación de medias pequeñas se realiza suponiendo varianzas iguales o distintas.

### 2.5 Hipótesis

La investigación pretende comprobar si se cumplen las siguientes hipótesis.

1. Hipótesis: Existe una diferencia significativa entre la altura media de los jugadores exteriores y la altura media de los jugadores interiores.

2. Hipótesis: Existe una diferencia significativa entre la mediana de altura de los jugadores exteriores y la mediana de altura de los jugadores interiores.

3. Hipótesis: Existe una diferencia significativa entre la proporción de jugadores exteriores que miden al menos 2,03 m y la proporción de jugadores interiores que miden al menos 2,03 m.

En los tres contrastes se plantea como hipótesis nula que los parámetros de los grupos son iguales y como alternativa que son distintos. Se utilizan contrastes bilaterales y un nivel de significación α=0,05.

### 2.6 Herramientas

El análisis se realizó en RStudio con R 4.6.1. Siguiendo la Práctica 11 se utilizaron BSDA para los contrastes z de muestras grandes, car para Levene y los gráficos Q-Q, y ggplot2 para los diagramas. También se emplearon t.test, wilcox.test y prop.test para los contrastes correspondientes.

## 3. Resultados

### 3.1 Normalidad de los datos (muestras pequeñas)

En la figura 1 se muestran los histogramas y gráficos Q-Q de las muestras pequeñas. Los puntos quedan dentro de las bandas del 95% y no se observan desviaciones claras de la normalidad. La tabla 2 recoge los resultados de Shapiro-Wilk.

![](PL2_Figura_01.png)

*Figura 1. Histogramas y gráficos Q-Q de las muestras pequeñas*

**Tabla 2. Pruebas de normalidad y homogeneidad**

| Comprobación | Grupo o muestra | Estadístico | p-valor | Resultado (α=0,05) |
| --- | --- | --- | --- | --- |
| Shapiro–Wilk | Exterior (n=20) | W=0,9257 | 0,1275 | No se rechaza normalidad |
| Shapiro–Wilk | Interior (n=20) | W=0,9797 | 0,9302 | No se rechaza normalidad |
| Levene | Ambos grupos | F(1,38)=9,6892 | 0,0035 | Varianzas distintas |

### 3.2 Análisis de homogeneidad de varianzas (muestras pequeñas)

El test de Levene da un p-valor de 0,0035, inferior a 0,05. Por tanto, se rechaza la igualdad de varianzas y, para comparar las medias de las muestras pequeñas, se utiliza el test t de Welch, que no requiere asumir varianzas iguales.

### 3.3 Intervalos de confianza

Los intervalos que aparecen a continuación tienen un nivel de confianza del 95%. La figura 2 permite ver la diferencia de distribución de alturas entre los grupos antes de comparar sus medias.

![](PL2_Figura_02.png)

*Figura 2. Diagrama de cajas de la altura según el grupo de posición*

#### 3.3.1 Intervalos de confianza para medias poblacionales

En las tablas 3 y 4 se presentan las medias muestrales y sus intervalos de confianza del 95%. Para las muestras grandes se utilizó z.test; para las pequeñas, t.test.

**Tabla 3. Intervalo de confianza para la media poblacional usando muestras grandes**

| Medida | Exterior | Interior |
| --- | --- | --- |
| Tamaño de muestra | 315 jugadores | 205 jugadores |
| Media muestral | 1,9319 m | 2,0765 m |
| IC del 95% para la media | [1,9246; 1,9393] m | [2,0703; 2,0828] m |

**Tabla 4. Intervalo de confianza para la media poblacional usando muestras pequeñas**

| Medida | Exterior | Interior |
| --- | --- | --- |
| Tamaño de muestra | 20 jugadores | 20 jugadores |
| Media muestral | 1,9240 m | 2,0965 m |
| IC del 95% para la media | [1,8876; 1,9604] m | [2,0757; 2,1173] m |

#### 3.3.2 Intervalos de confianza para la diferencia de medias poblacionales

La diferencia se define como la media de exteriores menos la de interiores. En la tabla 5 se resumen las estimaciones e intervalos del 95% con las dos muestras; si el intervalo no contiene cero, la diferencia es compatible con los datos.

**Tabla 5. Intervalos de confianza para la diferencia de medias**

| Medida | Muestra grande | Muestra pequeña |
| --- | --- | --- |
| Tamaños (exterior; interior) | 315; 205 | 20; 20 |
| Diferencia de medias (m) | −0,1446 | −0,1725 |
| IC del 95% para la diferencia (m) | [−0,1543; −0,1349] | [−0,2134; −0,1316] |

![](PL2_Figura_03.png)

*Figura 3. Intervalos del 95% para las medias por grupo*

![](PL2_Figura_04.png)

*Figura 4. Intervalos del 95% para la diferencia de medias*

#### 3.3.3 Intervalos de confianza para proporciones (muestras grandes)

Para esta parte se utilizaron las muestras grandes y se consideró jugador alto a quien mide al menos 2,03 m. Los intervalos del 95% se calcularon con el método de Wald indicado en la Práctica 11.

**Tabla 6. Intervalos de confianza para proporciones usando muestras grandes**

| Medida | Exterior | Interior |
| --- | --- | --- |
| Tamaño de muestra | 315 jugadores | 205 jugadores |
| Casos con altura ≥2,03 m | 23 | 183 |
| Proporción muestral | 0,0730 | 0,8927 |
| IC del 95% para la proporción | [0,0443; 0,1017] | [0,8503; 0,9351] |

![](PL2_Figura_05.png)

*Figura 5. Intervalos del 95% para la proporción de jugadores de 2,03 m o más*

#### 3.3.4 Intervalo de confianza para la diferencia de proporciones (muestras grandes)

La diferencia se calcula como proporción exterior menos proporción interior. En la tabla 7 se presenta su intervalo del 95%; que no incluya cero indica una diferencia entre las proporciones.

**Tabla 7. Intervalo de confianza para la diferencia de proporciones**

| Medida | Resultado |
| --- | --- |
| Tamaños (exterior; interior) | 315; 205 |
| Diferencia exterior − interior | −0,8197 |
| IC del 95% para la diferencia | [−0,8709; −0,7685] |

![](PL2_Figura_06.png)

*Figura 6. Intervalo del 95% para la diferencia de proporciones*

### 3.4 Contrastes de hipótesis

Las tablas 8, 9 y 10 recogen las hipótesis contrastadas, los estadísticos observados, sus regiones de aceptación y los p-valores para α=0,05. Para la prueba de rangos se usa la aproximación normal, como en la Práctica 11.

#### 3.4.1 Contraste de hipótesis sobre la diferencia de medias poblacionales

Se compararon las medias con un contraste z para las muestras grandes y un test t de Welch para las pequeñas. En ambos casos la hipótesis alternativa es que las medias son distintas.

**Tabla 8. Contraste de hipótesis sobre la diferencia de medias poblacionales**

| Hipótesis (H₀ / Hₐ) | Muestra | Estadístico observado | Región de aceptación | p-valor |
| --- | --- | --- | --- | --- |
| H₀: μE=μI; Hₐ: μE≠μI | Grande: 315 y 205 | Z=−29,36 | [−1,96; 1,96] | <2,2·10⁻¹⁶ |
| H₀: μE=μI; Hₐ: μE≠μI | Pequeña: 20 y 20 | t=−8,62; gl=30,20 | [−2,04; 2,04] | 1,234·10⁻⁹ |

#### 3.4.2 Contraste de hipótesis (no paramétrico) sobre las medianas poblacionales

Se utilizó la prueba de rangos de Mann-Whitney-Wilcoxon para comparar la localización de las dos distribuciones, con aproximación normal al ser los tamaños mayores que 10.

**Tabla 9. Contraste de hipótesis sobre la diferencia de medianas poblacionales**

| Hipótesis (H₀ / Hₐ) | Muestra y medianas | U observado | Z observado | Región de aceptación | p-valor |
| --- | --- | --- | --- | --- | --- |
| H₀: ME=MI; Hₐ: ME≠MI | Grande, mE=1,93; mI=2,08 m | 1.573,5 | −18,36 | [−1,96; 1,96] | <2,2·10⁻¹⁶ |
| H₀: ME=MI; Hₐ: ME≠MI | Pequeña, mE=1,93; mI=2,09 m | 3 | −5,32 | [−1,96; 1,96] | 1,017·10⁻⁷ |

#### 3.4.3 Contraste de hipótesis sobre la diferencia de proporciones poblacionales

Se contrastó la igualdad de proporciones con prop.test, usando la muestra grande y la clasificación de altura igual o superior a 2,03 m.

**Tabla 10. Contraste de hipótesis sobre la diferencia de proporciones poblacionales**

| Hipótesis nula (H₀) | Hipótesis alternativa (Hₐ) | Estadístico observado | Región de aceptación | p-valor |
| --- | --- | --- | --- | --- |
| pE=pI | pE≠pI | χ²=348,78 | [0; 3,84] | 7,831·10⁻⁷⁸ |

## 4. Análisis de resultados

### 4.1 Diferencia de medias poblacionales

En la muestra grande, la altura media es 1,9319 m para los exteriores y 2,0765 m para los interiores (tabla 1). La estimación de la diferencia exterior menos interior es −0,1446 m, aproximadamente 14,5 cm a favor de los interiores. En la muestra pequeña se observa la misma dirección: las medias son 1,9240 m y 2,0965 m, con una diferencia de −0,1725 m.

Los intervalos de las medias de ambos grupos no se solapan ni en la muestra grande ni en la pequeña (tablas 3 y 4, figura 3). La comparación directa de las diferencias confirma esa separación: los dos intervalos de la tabla 5 quedan por debajo de cero y la figura 4 muestra la misma dirección. Esto indica que, en el periodo y en los jugadores seleccionados, la media de altura de los interiores supera a la de los exteriores.

Los contrastes de la tabla 8 llevan a la misma conclusión. En la muestra grande se obtiene Z=−29,36 y p<2,2·10⁻¹⁶; en la pequeña, t=−8,62 y p=1,234·10⁻⁹. Ambos estadísticos quedan fuera de sus regiones de aceptación y ambos p-valores son menores que 0,05, por lo que se rechaza la igualdad de medias. La muestra grande ofrece una estimación más precisa; la pequeña procede de ella y sirve como comprobación del procedimiento, no como una muestra independiente.

### 4.2 Diferencia de medianas poblacionales

Las medianas de la muestra grande son 1,93 m en exteriores y 2,08 m en interiores; en la muestra pequeña son 1,93 m y 2,09 m, respectivamente (tablas 1 y 9). La diferencia observada va en la misma dirección que la de las medias: los jugadores interiores tienden a presentar alturas mayores.

La prueba de Mann–Whitney–Wilcoxon también muestra evidencia de diferencias en las dos muestras (tabla 9). Para la muestra grande, U=1.573,5 y Z≈−18,36; para la pequeña, U=3 y Z≈−5,32. Los dos valores de Z quedan fuera de la región de aceptación [−1,96; 1,96] y sus p-valores son inferiores a 0,05. Por tanto, se rechaza la hipótesis nula de igualdad de localización en ambos casos.

Esta prueba compara la posición relativa de las distribuciones. Se interpreta como una diferencia de medianas si sus formas son parecidas; por eso se considera junto con las medianas observadas y el diagrama de cajas, no de forma aislada.

### 4.3 Diferencia de proporciones poblacionales

Con el umbral definido de 2,03 m, 23 de los 315 exteriores (7,3%) y 183 de los 205 interiores (89,3%) se clasifican como jugadores altos (tabla 6). La figura 5 muestra una separación clara entre las proporciones y sus intervalos del 95%: [0,0443; 0,1017] para exteriores y [0,8503; 0,9351] para interiores.

La diferencia exterior menos interior es −0,8197, es decir, unos 82 puntos porcentuales. Su intervalo del 95% va de −0,8709 a −0,7685 (tabla 7) y no contiene cero; la figura 6 también muestra el intervalo completamente por debajo de cero. Las dos evidencias apuntan a una proporción mayor en el grupo interior.

El contraste de la tabla 10 confirma el resultado: χ²=348,78, con región de aceptación [0; 3,84] y p=7,831·10⁻⁷⁸. Se rechaza la igualdad de proporciones para el umbral elegido. Esta conclusión se refiere específicamente a jugadores de 2,03 m o más y no debe generalizarse a otros puntos de corte.

## 5. Conclusiones

A partir de los datos seleccionados de la ACB para 2016–2020 se observa una diferencia consistente entre los jugadores exteriores e interiores. Los interiores presentan una altura media y una mediana mayores, y la prueba de Mann–Whitney–Wilcoxon respalda una diferencia en la posición de las distribuciones.

También se observa una proporción claramente mayor de interiores con altura igual o superior a 2,03 m. Los intervalos y contrastes bilaterales permiten rechazar las tres hipótesis nulas planteadas al nivel α=0,05, para las medias, la localización comparada mediante rangos y las proporciones. El resultado de proporciones depende del umbral elegido.

El análisis describe a los jugadores incluidos en el archivo y el periodo seleccionado. Se descartó el registro con altura 0,00 m y se conservó una única temporada válida por jugador, por lo que las conclusiones no se trasladan automáticamente a otras temporadas ni a jugadores ausentes del conjunto de datos.

## 6. Referencias

Fernández Armas, A. (s. f.). ACB player stats 2022 [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/alefernandezarmas/acb-player-stats-2022

Hilera, J. R. (2026). Práctica 11: Informe de estadística inferencial. Universidad de Alcalá.

Universidad de Alcalá. (s. f.). PL2: Informe de estadística inferencial [Guía de la práctica de laboratorio].

---
title: "Series de tiempo - Weather Long-term Time Series Forecasting (2020)"
author: "Laura Rojas Prado - Sebastian Ortiz Florez"
date: "2025-11-03"
site: bookdown::bookdown_site
documentclass: book
bibliography:
- book.bib
- packages.bib
description: |
  
link-citations: true
github-repo: "rstudio/bookdown-demo"

output:
  bookdown::gitbook:
    config:
      toc:
        collapse: section
  bookdown::pdf_book:
    latex_engine: xelatex
    keep_tex: true
---

# Base de datos

La base de datos fue obtenida a partir de la plataforma kaggle en el siguiente link:

<https://www.kaggle.com/datasets/alistairking/weather-long-term-time-series-forecasting?resource=download>

El tiempo se registra cada 10 minutos durante todo el año 2020 y comprende 20 indicadores meteorológicos medidos en una estación meteorológica del Instituto Max Planck. El conjunto de datos proporciona mediciones atmosféricas completas que incluyen temperatura del aire, humedad, patrones de viento, radiación y precipitación. Con más de 52.560 puntos de datos por variable (365 días × 24 horas × 6 mediciones por hora), este muestreo de alta frecuencia ofrece información detallada sobre los patrones climáticos y las condiciones atmosféricas. Las mediciones incluyen tanto parámetros meteorológicos básicos como cantidades derivadas como el déficit de presión de vapor y la temperatura potencial, lo que las hace adecuadas tanto para la investigación meteorológica como para aplicaciones prácticas.

## Variables a trabajar

| **Siglas (Variable)** | **Descripción** |
|--------------------------|----------------------------------------------|
| date | Fecha y hora de la observación. |
| p | Presión atmosférica en milibares (mbar). |
| T | Temperatura del aire en grados Celsius (°C). |
| Tpot | Temperatura potencial en Kelvin (K), que representa la temperatura que tendría una masa de aire si se llevara a un nivel de presión estándar. |
| Tdew | Temperatura de punto de rocío en grados Celsius (°C), indica la temperatura a la cual el aire se satura de humedad. |
| rh | Humedad relativa en porcentaje (%), muestra la cantidad de humedad presente en el aire respecto al máximo que puede contener a esa temperatura. |
| VPmax | Presión máxima de vapor en milibares (mbar), representa la presión máxima ejercida por el vapor de agua a la temperatura dada. |
| VPact | Presión actual de vapor en milibares (mbar), indica la presión real ejercida por el vapor de agua en el aire. |
| VPdef | Déficit de presión de vapor en milibares (mbar), mide la diferencia entre la presión máxima y la actual, utilizada para evaluar el potencial de secado. |
| sh | Humedad específica en gramos por kilogramo (g/kg), muestra la masa de vapor de agua por kilogramo de aire. |
| H2OC | Concentración de vapor de agua en milimoles por mol (mmol/mol) de aire seco. |
| rho | Densidad del aire en gramos por metro cúbico (g/m³), refleja la masa de aire por unidad de volumen. |
| wv | Velocidad del viento en metros por segundo (m/s), mide el movimiento horizontal del aire. |
| max. wv | Velocidad máxima del viento en metros por segundo (m/s), indica la velocidad más alta registrada durante el período. |
| wd | Dirección del viento en grados (°), representa la dirección desde la cual sopla el viento. |
| rain | Precipitación total en milímetros (mm), muestra la cantidad de lluvia durante el período de observación. |
| raining | Duración de la lluvia en segundos (s), registra el tiempo total durante el cual ocurrió precipitación. |
| SWDR | Radiación solar de onda corta descendente en vatios por metro cuadrado (W/m²), mide la radiación solar entrante. |
| PAR | Radiación fotosintéticamente activa en micromoles por metro cuadrado por segundo (µmol/m²/s), indica la cantidad de luz disponible para la fotosíntesis. |
| max. PAR | Radiación fotosintéticamente activa máxima registrada durante el período de observación en µmol/m²/s. |
| Tlog | Temperatura registrada en grados Celsius (°C), posiblemente proveniente de un sensor o registrador secundario. |
| OT | Probablemente hace referencia a una “marca de tiempo operativa” o a un desfase temporal; puede requerir aclaración según el contexto del conjunto de datos. |

## Justificación de la selección de la base de datos

En este proyecto se trabajará con información meteorológica histórica proveniente del conjunto de datos Weather — Long Term Time Series Forecasting que fueron proporcionados por el Instituto Max Planck, que contiene registros diarios de variables climáticas como temperatura, humedad, velocidad del viento, radiación solar y presión atmosférica. Este tipo de información permite analizar el comportamiento del clima a lo largo del tiempo y desarrollar modelos de pronóstico que anticipen su evolución futura. Se enfocará en variables como la temperatura, la precipitación entre otras, por su impacto directo en sectores como la agricultura, la gestión del agua, la energía y la planificación urbana. Pronosticar estas variables es fundamental porque permite anticipar condiciones futuras, detectar patrones estacionales y reducir la incertidumbre en la toma de decisiones. Además, aporta valor agregado al facilitar la planificación de siembras, riegos y cosechas, mejorar la estimación de la demanda energética, prevenir riesgos ambientales y diseñar estrategias de adaptación frente al cambio climático. En conjunto, el análisis de esta base de datos permitirá generar información predictiva útil y de alto valor estratégico para distintos sectores económicos y ambientales.

# Lectura BD


``` r
# Cargar datos
df <- read.csv("cleaned_weather.csv")
```

## Librerias


``` r
#install.packages("forecast")
library(dplyr)
```

```
## Warning: package 'dplyr' was built under R version 4.4.3
```

```
## 
## Attaching package: 'dplyr'
```

```
## The following objects are masked from 'package:stats':
## 
##     filter, lag
```

```
## The following objects are masked from 'package:base':
## 
##     intersect, setdiff, setequal, union
```

``` r
library(ggplot2)
```

```
## Warning: package 'ggplot2' was built under R version 4.4.3
```

``` r
library(zoo)
```

```
## Warning: package 'zoo' was built under R version 4.4.3
```

```
## 
## Attaching package: 'zoo'
```

```
## The following objects are masked from 'package:base':
## 
##     as.Date, as.Date.numeric
```

``` r
library(tseries)
```

```
## Warning: package 'tseries' was built under R version 4.4.3
```

```
## Registered S3 method overwritten by 'quantmod':
##   method            from
##   as.zoo.data.frame zoo
```

``` r
library(forecast)
```

```
## Warning: package 'forecast' was built under R version 4.4.3
```

``` r
library(tidyr)
```

```
## Warning: package 'tidyr' was built under R version 4.4.3
```

``` r
library(corrplot)
```

```
## Warning: package 'corrplot' was built under R version 4.4.3
```

```
## corrplot 0.95 loaded
```

``` r
library(tidyverse)
```

```
## Warning: package 'tidyverse' was built under R version 4.4.2
```

```
## Warning: package 'tibble' was built under R version 4.4.3
```

```
## Warning: package 'readr' was built under R version 4.4.2
```

```
## Warning: package 'purrr' was built under R version 4.4.3
```

```
## Warning: package 'stringr' was built under R version 4.4.3
```

```
## Warning: package 'forcats' was built under R version 4.4.3
```

```
## Warning: package 'lubridate' was built under R version 4.4.2
```

```
## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
## ✔ forcats   1.0.1     ✔ readr     2.1.5
## ✔ lubridate 1.9.4     ✔ stringr   1.5.2
## ✔ purrr     1.1.0     ✔ tibble    3.3.0
```

```
## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
## ✖ dplyr::filter() masks stats::filter()
## ✖ dplyr::lag()    masks stats::lag()
## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors
```

## Exploración de la base de datos

### Estructura del dataset


``` r
# Vista general
head(df)
```

```
##                  date       p    T   Tpot  Tdew   rh VPmax VPact VPdef   sh
## 1 2020-01-01 00:10:00 1008.89 0.71 273.18 -1.33 86.1  6.43  5.54  0.89 3.42
## 2 2020-01-01 00:20:00 1008.76 0.75 273.22 -1.44 85.2  6.45  5.49  0.95 3.39
## 3 2020-01-01 00:30:00 1008.66 0.73 273.21 -1.48 85.1  6.44  5.48  0.96 3.39
## 4 2020-01-01 00:40:00 1008.64 0.37 272.86 -1.64 86.3  6.27  5.41  0.86 3.35
## 5 2020-01-01 00:50:00 1008.61 0.33 272.82 -1.50 87.4  6.26  5.47  0.79 3.38
## 6 2020-01-01 01:00:00 1008.44 0.34 272.84 -1.54 87.1  6.26  5.45  0.81 3.37
##   H2OC     rho   wv max..wv    wd rain raining SWDR PAR max..PAR  Tlog
## 1 5.49 1280.62 1.02    1.60 224.3    0       0    0   0        0 11.45
## 2 5.45 1280.33 0.43    0.84 206.8    0       0    0   0        0 11.51
## 3 5.43 1280.29 0.61    1.48 197.1    0       0    0   0        0 11.60
## 4 5.37 1281.97 1.11    1.48 206.4    0       0    0   0        0 11.70
## 5 5.42 1282.08 0.49    1.40 209.6    0       0    0   0        0 11.81
## 6 5.41 1281.84 0.63    1.32 188.0    0       0    0   0        0 11.91
```

``` r
# Dimensiones
dim(df)
```

```
## [1] 52696    21
```

``` r
# Estructura de los datos
str(df)
```

```
## 'data.frame':	52696 obs. of  21 variables:
##  $ date    : chr  "2020-01-01 00:10:00" "2020-01-01 00:20:00" "2020-01-01 00:30:00" "2020-01-01 00:40:00" ...
##  $ p       : num  1009 1009 1009 1009 1009 ...
##  $ T       : num  0.71 0.75 0.73 0.37 0.33 0.34 0.19 0.03 0.11 0.22 ...
##  $ Tpot    : num  273 273 273 273 273 ...
##  $ Tdew    : num  -1.33 -1.44 -1.48 -1.64 -1.5 -1.54 -1.65 -1.7 -1.61 -1.62 ...
##  $ rh      : num  86.1 85.2 85.1 86.3 87.4 87.1 87.4 88.1 88.1 87.4 ...
##  $ VPmax   : num  6.43 6.45 6.44 6.27 6.26 6.26 6.19 6.12 6.16 6.2 ...
##  $ VPact   : num  5.54 5.49 5.48 5.41 5.47 5.45 5.41 5.39 5.43 5.42 ...
##  $ VPdef   : num  0.89 0.95 0.96 0.86 0.79 0.81 0.78 0.73 0.73 0.78 ...
##  $ sh      : num  3.42 3.39 3.39 3.35 3.38 3.37 3.34 3.33 3.35 3.35 ...
##  $ H2OC    : num  5.49 5.45 5.43 5.37 5.42 5.41 5.37 5.35 5.38 5.38 ...
##  $ rho     : num  1281 1280 1280 1282 1282 ...
##  $ wv      : num  1.02 0.43 0.61 1.11 0.49 0.63 0.88 1.05 0.9 0.62 ...
##  $ max..wv : num  1.6 0.84 1.48 1.48 1.4 1.32 1.28 1.64 1.72 1.04 ...
##  $ wd      : num  224 207 197 206 210 ...
##  $ rain    : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ raining : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ SWDR    : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ PAR     : num  0 0 0 0 0 0 0 0 0 0 ...
##  $ max..PAR: num  0 0 0 0 0 0 0 0 0 0 ...
##  $ Tlog    : num  11.4 11.5 11.6 11.7 11.8 ...
```

Se realiza la conversión de la columna date a formato fecha


``` r
df$date <- as.Date(df$date)
```

### Análisis de valores faltantes


``` r
colSums(is.na(df))
```

```
##     date        p        T     Tpot     Tdew       rh    VPmax    VPact 
##        0        0        0        0        0        0        0        0 
##    VPdef       sh     H2OC      rho       wv  max..wv       wd     rain 
##        0        0        0        0        0        0        0        0 
##  raining     SWDR      PAR max..PAR     Tlog 
##        0        0        0        0        0
```

### Estadísticos descriptivos por variable


``` r
summary(df)
```

```
##       date                  p                T              Tpot      
##  Min.   :2020-01-01   Min.   : 955.6   Min.   :-6.44   Min.   :266.2  
##  1st Qu.:2020-04-01   1st Qu.: 984.8   1st Qu.: 4.59   1st Qu.:278.6  
##  Median :2020-07-02   Median : 990.9   Median :10.23   Median :284.3  
##  Mean   :2020-07-01   Mean   : 990.0   Mean   :10.82   Mean   :284.8  
##  3rd Qu.:2020-10-01   3rd Qu.: 995.9   3rd Qu.:16.18   3rd Qu.:290.3  
##  Max.   :2021-01-01   Max.   :1020.1   Max.   :34.80   Max.   :309.1  
##       Tdew                rh             VPmax           VPact       
##  Min.   :-13.8100   Min.   : 21.16   Min.   : 3.77   Min.   : 2.090  
##  1st Qu.:  0.7775   1st Qu.: 58.82   1st Qu.: 8.48   1st Qu.: 6.460  
##  Median :  5.2600   Median : 75.40   Median :12.48   Median : 8.890  
##  Mean   :  5.4091   Mean   : 72.49   Mean   :14.49   Mean   : 9.677  
##  3rd Qu.:  9.7000   3rd Qu.: 87.90   3rd Qu.:18.42   3rd Qu.:12.050  
##  Max.   : 20.5000   Max.   :100.00   Max.   :55.67   Max.   :24.160  
##      VPdef             sh              H2OC             rho      
##  Min.   : 0.00   Min.   : 1.300   Min.   : 2.090   Min.   :1107  
##  1st Qu.: 1.17   1st Qu.: 4.070   1st Qu.: 6.530   1st Qu.:1184  
##  Median : 2.74   Median : 5.610   Median : 8.990   Median :1211  
##  Mean   : 4.81   Mean   : 6.111   Mean   : 9.782   Mean   :1211  
##  3rd Qu.: 6.44   3rd Qu.: 7.620   3rd Qu.:12.200   3rd Qu.:1237  
##  Max.   :42.10   Max.   :15.400   Max.   :24.530   Max.   :1319  
##        wv               max..wv             wd             rain         
##  Min.   :-9999.000   Min.   : 0.000   Min.   :  0.0   Min.   : 0.00000  
##  1st Qu.:    1.000   1st Qu.: 1.770   1st Qu.:141.1   1st Qu.: 0.00000  
##  Median :    1.770   Median : 3.000   Median :195.5   Median : 0.00000  
##  Mean   :    1.996   Mean   : 3.633   Mean   :176.9   Mean   : 0.01177  
##  3rd Qu.:    2.920   3rd Qu.: 4.850   3rd Qu.:226.7   3rd Qu.: 0.00000  
##  Max.   :   13.770   Max.   :22.900   Max.   :360.0   Max.   :11.20000  
##     raining            SWDR              PAR             max..PAR       
##  Min.   :  0.00   Min.   :   0.00   Min.   :   0.00   Min.   :-9999.00  
##  1st Qu.:  0.00   1st Qu.:   0.00   1st Qu.:   0.00   1st Qu.:    0.00  
##  Median :  0.00   Median :   2.82   Median :   9.67   Median :   13.12  
##  Mean   : 25.91   Mean   : 131.33   Mean   : 259.86   Mean   :  308.60  
##  3rd Qu.:  0.00   3rd Qu.: 182.90   3rd Qu.: 366.44   3rd Qu.:  434.26  
##  Max.   :600.00   Max.   :1115.29   Max.   :2131.76   Max.   : 2498.94  
##       Tlog      
##  Min.   : 6.90  
##  1st Qu.:15.24  
##  Median :20.44  
##  Mean   :21.52  
##  3rd Qu.:26.82  
##  Max.   :49.09
```

``` r
df %>%
  select(-date) %>%
  summarise(across(everything(),
                   list(media = mean,
                        sd = sd,
                        min = min,
                        max = max),
                   na.rm = TRUE))
```

```
## Warning: There was 1 warning in `summarise()`.
## ℹ In argument: `across(...)`.
## Caused by warning:
## ! The `...` argument of `across()` is deprecated as of dplyr 1.1.0.
## Supply arguments directly to `.fns` through an anonymous function instead.
## 
##   # Previously
##   across(a:b, mean, na.rm = TRUE)
## 
##   # Now
##   across(a:b, \(x) mean(x, na.rm = TRUE))
```

```
##    p_media     p_sd  p_min   p_max  T_media     T_sd T_min T_max Tpot_media
## 1 989.9892 9.207149 955.58 1020.07 10.81824 7.468671 -6.44  34.8   284.7969
##    Tpot_sd Tpot_min Tpot_max Tdew_media  Tdew_sd Tdew_min Tdew_max rh_media
## 1 7.616995   266.19   309.13   5.409105 5.956722   -13.81     20.5 72.48713
##      rh_sd rh_min rh_max VPmax_media VPmax_sd VPmax_min VPmax_max VPact_media
## 1 19.23026  21.16    100    14.48705  7.63296      3.77     55.67    9.676828
##   VPact_sd VPact_min VPact_max VPdef_media VPdef_sd VPdef_min VPdef_max
## 1 4.023504      2.09     24.16    4.810131  5.53932         0      42.1
##   sh_media    sh_sd sh_min sh_max H2OC_media  H2OC_sd H2OC_min H2OC_max
## 1 6.111159 2.561536    1.3   15.4   9.782341 4.082684     2.09    24.53
##   rho_media   rho_sd rho_min rho_max wv_media    wv_sd wv_min wv_max
## 1  1210.883 36.43022 1107.38 1318.52 1.995935 43.59693  -9999  13.77
##   max..wv_media max..wv_sd max..wv_min max..wv_max wd_media    wd_sd wd_min
## 1      3.632807   2.462467           0        22.9 176.8503 81.19484      0
##   wd_max rain_media   rain_sd rain_min rain_max raining_media raining_sd
## 1    360 0.01177319 0.1232892        0     11.2      25.90747   111.5034
##   raining_min raining_max SWDR_media  SWDR_sd SWDR_min SWDR_max PAR_media
## 1           0         600   131.3318 215.7351        0  1115.29  259.8634
##     PAR_sd PAR_min PAR_max max..PAR_media max..PAR_sd max..PAR_min max..PAR_max
## 1 422.7865       0 2131.76       308.6019    569.9568        -9999      2498.94
##   Tlog_media Tlog_sd Tlog_min Tlog_max
## 1   21.51521 7.79062      6.9    49.09
```

### Datos de la serie


``` r
# Primera fila
slice_head(df, n = 1)
```

```
##         date       p    T   Tpot  Tdew   rh VPmax VPact VPdef   sh H2OC     rho
## 1 2020-01-01 1008.89 0.71 273.18 -1.33 86.1  6.43  5.54  0.89 3.42 5.49 1280.62
##     wv max..wv    wd rain raining SWDR PAR max..PAR  Tlog
## 1 1.02     1.6 224.3    0       0    0   0        0 11.45
```


``` r
# Última fila
slice_tail(df, n = 1)
```

```
##         date      p    T   Tpot  Tdew   rh VPmax VPact VPdef   sh H2OC     rho
## 1 2021-01-01 978.24 2.01 276.89 -0.66 82.4  7.06  5.82  1.24 3.71 5.95 1235.71
##     wv max..wv    wd rain raining SWDR PAR max..PAR  Tlog
## 1 0.57    1.08 221.3    0       0    0   0        0 13.48
```

### Distribución y correlaciones


``` r
df %>%
  select(-date) %>%
  pivot_longer(cols = everything(),
               names_to = "variable",
               values_to = "valor") %>%
  ggplot(aes(valor)) +
  geom_histogram(bins = 30, fill = "steelblue") +
  facet_wrap(~variable, scales = "free") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-9-1.png" width="672" />


``` r
# Correlación entre variables climáticas

matriz_cor <- cor(df %>% select(-date), use = "complete.obs")
corrplot(matriz_cor, method = "color", type = "upper")
```

<img src="index_files/figure-html/unnamed-chunk-10-1.png" width="672" />

# Analisis de series

| Componente | Qué muestra |
|--------------------------|----------------------------------------------|
| Serie original | Evolución completa con ruido |
| Promedio móvil | Suaviza la serie y revela la tendencia anual |
| Rezago | Muestra dependencia temporal (temperatura de hoy depende de la de ayer) |
| Estacionalidad | Patrón repetitivo semanal en el clima |

## Serie original (diaria)


``` r
# Promediar por día (en caso de que haya datos horarios)
daily <- df %>%
  group_by(date) %>%
  summarise(T = mean(T, na.rm = TRUE))

# Convertir a serie temporal (frecuencia diaria)
ts_T <- ts(daily$T, frequency = 7)  # 7 para capturar estacionalidad semanal
```





``` r
# Gráfico de la serie original
autoplot(ts_T) +
  ggtitle("Temperatura diaria") +
  xlab("Tiempo - Semanas") + ylab("Temperatura (°C)")+
  ylab("Temperatura (°C)") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

<img src="index_files/figure-html/unnamed-chunk-13-1.png" width="672" />

## Promedio móvil (Media Móvil 7 días)


``` r
# Promedios móviles
daily$MA7 <- rollmean(daily$T, k = 7, fill = NA, align = "right")
daily$MA30 <- rollmean(daily$T, k = 30, fill = NA, align = "right")
```


``` r
ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Temperatura diaria"), size = 0.6) +
  geom_line(aes(y = MA7, color = "Media móvil 7 días"), size = 1) +
  geom_line(aes(y = MA30, color = "Media móvil 30 días"), size = 1) +
  labs(
    title = "Temperatura con Promedios Móviles",
    x = "Tiempo",
    y = "Temperatura (°C)",
    color = "Leyenda"
  ) +
  scale_color_manual(
    values = c(
      "Temperatura diaria" = "orange",
      "Media móvil 7 días" = "#4A90E2",
      "Media móvil 30 días" = "#003366"
    )
  ) +
  scale_x_date(
    date_breaks = "1 month",
    date_labels = "%b %Y"
  ) +
  theme_minimal() +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Warning: Using `size` aesthetic for lines was deprecated in ggplot2 3.4.0.
## ℹ Please use `linewidth` instead.
## This warning is displayed once every 8 hours.
## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
## generated.
```

```
## Warning: Removed 6 rows containing missing values or values outside the scale range
## (`geom_line()`).
```

```
## Warning: Removed 29 rows containing missing values or values outside the scale range
## (`geom_line()`).
```

<img src="index_files/figure-html/unnamed-chunk-15-1.png" width="100%" />

| Serie        | Qué muestra                                                  |
|------------------------|------------------------------------------------|
| T (original) | fluctuaciones reales día a día (ruido)                       |
| MA7          | tendencia suave a corto plazo, reduce variabilidad semanal   |
| MA30         | tendencia general del clima, eliminando ruido de corto plazo |

Con el promedio móvil se observa que la serie de temperatura presenta fluctuaciones diarias importantes, pero mantiene una tendencia más clara cuando se suaviza con ventanas móviles de 7 y 30 días. La MA7 revela variaciones semanales, mientras que la MA30 permite ver la tendencia de fondo eliminando gran parte del ruido diario, facilitando la detección de ciclos y patrones a mayor escala.

## Rezagos (Lag 30 días)


``` r
daily$T_lag1 <- lag(daily$T, 30)

ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Original"), alpha = 0.7, size = 0.8) +
  geom_line(aes(y = T_lag1, color = "Rezago (lag 30)"), alpha = 0.8, size = 0.8) +
  ggtitle("Temperatura vs Rezago 30 días") +
  ylab("Temperatura (°C)") +
  scale_color_manual(values = c("Original" = "orange", "Rezago (lag 30)" = "blue")) +
  scale_x_date(date_breaks = "1 months", date_labels = "%b %Y") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Warning: Removed 30 rows containing missing values or values outside the scale range
## (`geom_line()`).
```

<img src="index_files/figure-html/unnamed-chunk-16-1.png" width="100%" />

La línea naranja representa los valores reales de temperatura día a día, mientras que la línea azul muestra la misma serie desplazada 30 días, es decir, con un rezago de un mes. Ambas curvas presentan un patrón estacional claro, con incrementos en verano y descensos en invierno. La similitud entre la serie original y su rezago confirma una fuerte dependencia temporal a 30 días, evidenciando autocorrelación en los datos. Este comportamiento indica que la temperatura sigue un patrón continuo y predecible a lo largo del tiempo, lo que es fundamental para entender su dinámica.

## Descomposición estacional


``` r
descomp <- decompose(ts_T, type = "additive")
```


``` r
autoplot(descomp) +
  labs(
    title = "Descomposición estacional aditiva (frecuencia semanal)",
    x = "Semanas",
    y = "Temperatura (°C)"
  ) +
  scale_x_continuous(
    breaks = seq(1, length(ts_T), by = 1),           # cada semana
    labels = seq(1, length(ts_T), by = 1)            # etiquetas semanales
  ) +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Scale for x is already present.
## Adding another scale for x, which will replace the existing scale.
```

<img src="index_files/figure-html/unnamed-chunk-18-1.png" width="100%" />

data → la serie original

trend → la tendencia a largo plazo

seasonal → los patrones que se repiten (por ejemplo, cada año o cada mes)

remainder → el ruido o variación aleatoria

La serie presenta un patrón estacional claro: las temperaturas aumentan progresivamente hacia los meses de verano y disminuyen en invierno, reflejando una tendencia anual marcada. La descomposición estacional aditiva permite separar tres componentes principales: la tendencia, que captura el aumento y disminución de la temperatura a lo largo del año; la estacionalidad, que refleja la repetición cíclica de estos comportamientos cada año; y el residuo, que presenta fluctuaciones pequeñas y sin patrón definido, indicando que la tendencia y la estacionalidad explican la mayor parte de la dinámica de la serie.

### Evaluación de estacionariedad


``` r
adf.test(ts_T)
```

```
## 
## 	Augmented Dickey-Fuller Test
## 
## data:  ts_T
## Dickey-Fuller = -1.4447, Lag order = 7, p-value = 0.8114
## alternative hypothesis: stationary
```

Si el p-value \> 0.05, no rechazamos la hipótesis nula → la serie no es estacionaria.

Si el p-value \< 0.05, sí es estacionaria.

Como el valor p (0.8114) es mayor que 0.05, no se rechaza la hipótesis nula, lo que indica que la serie **no es estacionaria**. Esto coincide con la presencia de una tendencia y estacionalidad observadas en los gráficos iniciales. En este caso, el resultado esperado es p-value alto, porque la temperatura muestra una clara tendencia anual. Por lo tanto, debemos aplicar alguna técnica para hacerla estacionaria.

## Variabilidad


``` r
# Convertir la fecha a clase Date (si aún no lo está)
df$date <- as.POSIXct(df$date)

# Agrupar por día y calcular media y sd diaria
variabilidad <- df %>%
  group_by(fecha = as.Date(date)) %>%
  summarise(media_T = mean(T, na.rm = TRUE),
            sd_T = sd(T, na.rm = TRUE))

# Graficar relación media vs. desviación estándar
ggplot(variabilidad, aes(x = media_T, y = sd_T)) +
  geom_point(color = "blue", alpha = 0.5) +
  geom_smooth(method = "lm", se = FALSE, color = "red") +
  ggtitle("Relación entre el nivel promedio y la variabilidad diaria de la temperatura") +
  xlab("Temperatura promedio (°C)") +
  ylab("Desviación estándar diaria (°C)")+
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## `geom_smooth()` using formula = 'y ~ x'
```

```
## Warning: Removed 1 row containing non-finite outside the scale range
## (`stat_smooth()`).
```

```
## Warning: Removed 1 row containing missing values or values outside the scale range
## (`geom_point()`).
```

<img src="index_files/figure-html/unnamed-chunk-20-1.png" width="100%" />

El gráfico muestra la relación entre la temperatura promedio diaria y la variabilidad diaria de la temperatura, medida como desviación estándar. Se observa una tendencia positiva clara, reflejada en la línea de regresión, que indica que a medida que aumenta la temperatura promedio, también se incrementa la variabilidad térmica diaria. Lo que supone que en días más cálidos la fluctuación de temperatura dentro del día es mayor. A pesar de esta tendencia, la dispersión de los datos alrededor de la línea ajustada indica que otros factores influyen en la variabilidad, por lo que la relación no es determinista (*el resultado siempre es el mismo bajo las mismas condiciones*), sino estadística (*el resultado puede variar y se describe mediante probabilidades*). El análisis abarca un rango amplio de temperaturas promedio, desde valores cercanos a 0 °C hasta más de 25 °C, mostrando que esta dinámica es consistente en distintas condiciones térmicas.

## Transformaciones

### Comprobación de transformación Box-Cox


``` r
ts_T_BoxCox <- ts_T

BoxCox.lambda(ts_T_BoxCox)
```

```
## Warning in guerrero(x, lower, upper): Guerrero's method for selecting a Box-Cox
## parameter (lambda) is given for strictly positive data.
```

```
## [1] 1.078335
```

Si λ ≈ 1 → no es necesario transformar.

Si λ ≠ 1 (por ejemplo 0 o 0.5) → se recomienda aplicar BoxCox(ts_T, lambda).

Para determinar si era necesaria una transformación de escala (como logarítmica o Box-Cox), se analizó la relación entre el nivel promedio y la variabilidad de la serie de temperatura. El gráfico de dispersión entre la media diaria y la desviación estándar diaria muestra una relación casi horizontal, lo cual indica que la varianza permanece constante a lo largo del tiempo.

Asimismo, el cálculo del parámetro de transformación Box-Cox (λ ≈ 1) confirma que no es necesaria ninguna transformación adicional.

### Comprobación de transformación logaritmica


``` r
# Ajustar la serie para que todos los valores sean positivos
min_T <- min(daily$T, na.rm = TRUE)
daily$T_log <- log(daily$T - min_T + 1)
```


``` r
ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Original"), linewidth = 0.6) +
  geom_line(aes(y = T_log, color = "Logarítmica"), linewidth = 0.6) +
  labs(
    title = "Comparación entre serie original y transformación logarítmica",
    x = "Fecha",
    y = "Valor (Temperatura o Log)",
    color = "Serie"
  ) +
  scale_color_manual(values = c("Original" = "orange", "Logarítmica" = "red")) +
  theme_minimal()+
  scale_x_date(date_breaks = "1 months", date_labels = "%b %Y") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

<img src="index_files/figure-html/unnamed-chunk-23-1.png" width="100%" />

Se evaluó la necesidad de aplicar una transformación logarítmica para estabilizar la variabilidad de la serie de temperatura. Dado que la variable incluye valores negativos, se aplicó un logaritmo desplazado (log(T − min(T) + 1)).

En la comparación visual entre la serie original y la logarítmica, se observa que la transformación reduce la escala general de los valores, pero no modifica de forma sustancial la estructura temporal ni las fluctuaciones relativas. Las oscilaciones permanecen estables a lo largo del tiempo, lo que indica que la varianza de la serie es aproximadamente constante.

Aunque la transformación logarítmica comprime los valores más altos, no es necesaria en este caso, ya que la variabilidad de la temperatura no depende del nivel promedio, y la serie mantiene una dispersión uniforme a lo largo del año.

## Diferenciación


``` r
# Primera diferenciación
ts_T_diff <- diff(ts_T)

# Prueba de estacionariedad sobre la serie diferenciada
adf.test(ts_T_diff)
```

```
## Warning in adf.test(ts_T_diff): p-value smaller than printed p-value
```

```
## 
## 	Augmented Dickey-Fuller Test
## 
## data:  ts_T_diff
## Dickey-Fuller = -10.016, Lag order = 7, p-value = 0.01
## alternative hypothesis: stationary
```

Si el p-value \> 0.05, no rechazamos la hipótesis nula → la serie no es estacionaria.

Si el p-value \< 0.05, sí es estacionaria.

El test ADF sobre la serie diferenciada arrojó un p-value = 0.01, permitiendo rechazar la hipótesis nula y concluyendo que la serie diferenciada **es estacionaria**.


``` r
daily$T_diff <- c(NA, diff(daily$T))

ggplot(daily, aes(x = date)) +
  geom_line(aes(y = T, color = "Original"), size = 0.8, alpha = 0.7) +
  geom_line(aes(y = T_diff, color = "Diferenciada (1er orden)"), size = 0.8, alpha = 0.8) +
  labs(
    title = "Comparación entre serie original y diferenciada",
    x = "Fecha", y = "Temperatura (°C)",
    color = "Serie"
  ) +
  scale_color_manual(values = c("Original" = "orange", "Diferenciada (1er orden)" = "#584")) +
  theme_minimal()+
  scale_x_date(date_breaks = "1 months", date_labels = "%b %Y") +
  theme(
    axis.text.x = element_text(angle = 90, hjust = 1),  # rotar etiquetas de fechas para mejor lectura
    plot.title = element_text(hjust = 0.5, face = "bold")  # centrar título y negrita
  )
```

```
## Warning: Removed 1 row containing missing values or values outside the scale range
## (`geom_line()`).
```

<img src="index_files/figure-html/unnamed-chunk-25-1.png" width="100%" />

La gráfica compara la temperatura original con la serie diferenciada de primer orden; mientras la serie original muestra una clara tendencia estacional, la serie diferenciada elimina esa tendencia y queda centrada alrededor de cero con variaciones más constantes, lo que indica que la diferenciación logra que la serie sea más estacionaria y adecuada para análisis y modelado.

## Conclusión

La **descomposición** de la serie de temperatura revela una tendencia anual y un patrón estacional claro, mientras que la prueba de **estacionariedad (ADF)** confirma que la serie original **no es estacionaria** debido a esta estructura. La **variabilidad** es constante a lo largo del tiempo, lo que **descarta** la necesidad de transformaciones como **Box-Cox** o **logarítmicas** para estabilizar la varianza. Sin embargo, la **diferenciación** de primer orden resulta necesaria y efectiva para eliminar la tendencia y estacionalidad, logrando una serie **estacionaria** apta para modelado. Por tanto, solo se aplica **diferenciación** para controlar la tendencia, mientras que las **otras transformaciones no son necesaria*s*** dado el comportamiento observado de la serie.

# Modelos de pronóstico

## Suavizamiento exponencial

El suavizamiento exponencial es una técnica de pronóstico utilizada para reducir la variabilidad aleatoria de una serie temporal. Su principio se basa en asignar mayores ponderaciones a las observaciones más recientes, lo que permite que el modelo se adapte rápidamente a los cambios en la tendencia o en los patrones estacionales. Existen tres versiones principales del método: el suavizamiento simple, que modela únicamente el nivel de la serie; el método de Holt, que incorpora la tendencia; y el modelo Holt-Winters, que además considera la estacionalidad. Esta metodología resulta especialmente útil en series meteorológicas, donde los patrones de variación suelen presentar componentes tanto tendenciales como estacionales.

### Suavizamiento exponencial simple


``` r
library(forecast)

n <- length(ts_T)

# 30 días para test
train <- ts_T[1:(n - 30)]
test  <- ts_T[(n - 29):n]

# Serie temporal de entrenamiento
ts_train <- ts(train, frequency = 7, start = 1)

# Modelo SES con horizonte de 30 días
ses_T <- ses(ts_train, h = 30)

# Gráfico
autoplot(ses_T) +
  ggtitle("Pronóstico de temperatura - Suavizamiento Exponencial Simple") +
  xlab("Tiempo") + ylab("Temperatura (°C)") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-26-1.png" width="672" />

En el gráfico, se observa que el modelo genera una línea suavizada que atenúa las fluctuaciones de corto plazo y refleja el comportamiento promedio de la temperatura en el tiempo. Sin embargo, al tratarse de un método que solo considera el nivel de la serie, no logra capturar de manera adecuada las variaciones estacionales ni las tendencias más prolongadas. El pronóstico tiende hacia un valor constante, mientras que las bandas de color azul representan el aumento de la incertidumbre a medida que se proyectan más periodos hacia el futuro.

#### Evaluación del modelo


``` r
Box.test(residuals(ses_T), lag = 20, type = "Ljung-Box")
```

```
## 
## 	Box-Ljung test
## 
## data:  residuals(ses_T)
## X-squared = 47.434, df = 20, p-value = 0.0005105
```

Se aplicó la prueba de Box-Ljung a los residuos del modelo de suavizamiento exponencial simple (SES) con el fin de verificar si existía autocorrelación en los errores del ajuste.

-   Estadístico X² = 47.434: mide el grado de desviación de los residuos respecto al comportamiento esperado bajo independencia. Un valor elevado indica la presencia de correlación entre los errores en distintos rezagos.

-   Grados de libertad = 20: corresponden al número de rezagos considerados en la prueba.

-   Valor p = 0.0005105: representa la probabilidad de obtener un estadístico igual o mayor al observado bajo la hipótesis de independencia.

Dado que el valor p es menor a 0.05, se **rechaza la hipótesis nula** de independencia de los residuos. Esto implica que el modelo SES no logra eliminar completamente la autocorrelación, es decir, aún quedan patrones temporales sin explicar.

Aunque el suavizamiento exponencial simple proporciona un ajuste razonable al capturar el nivel general de la serie, no describe de manera adecuada la estructura temporal completa.

### Suavizamiento exponencial doble (Holt)


``` r
# --- División de los datos ---
n <- length(ts_T)

# 30 días para test
train <- ts_T[1:(n - 30)]
test  <- ts_T[(n - 29):n]

# Serie temporal de entrenamiento
ts_train <- ts(train, frequency = 7, start = 1)

# --- Modelo Holt sobre entrenamiento ---
holt_T <- holt(ts_train, h = 30)

# --- Gráfico del pronóstico ---
autoplot(holt_T) +
  ggtitle("Pronóstico de temperatura - Modelo Holt (Suavizamiento Exponencial Doble)") +
  xlab("Tiempo") + ylab("Temperatura (°C)") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-28-1.png" width="672" />

El gráfico presenta la proyección de la temperatura diaria mediante el método de suavizamiento exponencial doble de Holt, el cual incorpora tanto el nivel como la tendencia de la serie temporal. Se aprecia que el modelo reproduce de forma adecuada las fluctuaciones observadas en los datos históricos, capturando el aumento progresivo y la posterior disminución de la temperatura. En la zona de pronóstico, el intervalo de confianza se amplía gradualmente, lo que indica un incremento en la incertidumbre de las estimaciones a medida que se avanza en el horizonte temporal.

#### Evaluación del modelo


``` r
Box.test(residuals(holt_T), lag = 20, type = "Ljung-Box")
```

```
## 
## 	Box-Ljung test
## 
## data:  residuals(holt_T)
## X-squared = 47.399, df = 20, p-value = 0.0005161
```

Se aplicó la prueba de Box-Ljung a los residuos del modelo de suavizamiento exponencial doble de Holt para evaluar si los errores presentaban autocorrelación.

-   Estadístico X² = 47.399: mide cuánto difieren los residuos del comportamiento esperado bajo independencia. Un valor elevado sugiere que aún existe correlación entre los errores en distintos rezagos.

-   Grados de libertad = 20: corresponden al número de rezagos considerados en la prueba.

-   Valor p = 0.0005161: indica la probabilidad de observar un estadístico tan grande si los residuos fueran realmente independientes.

Dado que el valor p es menor a 0.05, **se rechaza la hipótesis nula** de independencia, concluyéndose que los residuos mantienen cierto grado de autocorrelación.

Aunque el modelo de Holt mejora el ajuste respecto al suavizamiento exponencial simple al incorporar la tendencia, no logra eliminar completamente la dependencia temporal.

## Holt-Winters

El modelo Holt-Winters se aplicó a la variable de temperatura diaria con el propósito de identificar y proyectar los patrones de comportamiento presentes en la serie. Este método resulta útil ya que la temperatura muestra variaciones tanto de tendencia como de estacionalidad a lo largo del tiempo. Mediante el suavizado exponencial triple que ofrece Holt-Winters, es posible capturar estos cambios y generar pronósticos más precisos. La ejecución de HoltWinters permite ajustar automáticamente los parámetros de nivel, tendencia y estacionalidad, adaptando el modelo a la dinámica propia de la serie climática analizada con los valores optimos.



``` r
# longitud total
n <- length(ts_T)

# 30 días para test
train <- ts_T[1:(n - 30)]
test  <- ts_T[(n - 29):n]

# convertir el set de entrenamiento en serie temporal
ts_train <- ts(train, frequency = 7, start = 1)

hw_T <- HoltWinters(ts_train)
```

```
## Warning in HoltWinters(ts_train): optimization difficulties: ERROR:
## ABNORMAL_TERMINATION_IN_LNSRCH
```

``` r
pred_hw <- forecast(hw_T, h = 30)
```


### Ajuste del modelo


``` r
hw_T
```

```
## Holt-Winters exponential smoothing with trend and additive seasonal component.
## 
## Call:
## HoltWinters(x = ts_train)
## 
## Smoothing parameters:
##  alpha: 0.9112976
##  beta : 0.006339951
##  gamma: 1
## 
## Coefficients:
##           [,1]
## a   0.66183592
## b  -0.02106889
## s1 -1.37299045
## s2 -1.36918936
## s3 -0.79192769
## s4 -0.27090805
## s5 -0.66941855
## s6 -1.23460214
## s7 -0.62572481
```

*α (alpha)* → controla cuánto peso se da a los valores más recientes en el nivel de la serie.

-   alpha = 0.91 → el modelo da mucho peso a los valores recientes, lo que indica que la temperatura cambia rápido y las observaciones nuevas son más informativas

*β (beta)* → controla cuánto se suaviza la tendencia (si la temperatura sube o baja con el tiempo).

-   beta = 0.0063 → la tendencia cambia lentamente; el modelo considera que la dirección general (subida/bajada) es estable.

*γ (gamma)* → controla el ajuste de la estacionalidad (los patrones repetitivos, por ejemplo, diarios o semanales).

-   gamma = 1 → la estacionalidad varía mucho y el modelo la ajusta completamente a los valores más recientes.




``` r
# Gráfico del ajuste
plot(hw_T, main = "Ajuste del modelo Holt-Winters", ylab = "Temperatura (°C)", xlab = "Semanas")
```

<img src="index_files/figure-html/unnamed-chunk-32-1.png" width="100%" />

El modelo Holt-Winters reproduce adecuadamente la tendencia y la estacionalidad general de la temperatura semanal. Sin embargo, aunque visualmente el ajuste parece bueno, las pruebas de independencia de los residuos (Box-Ljung) indican que aún existen patrones no explicados por completo. Esto sugiere que el modelo describe bien el comportamiento global, pero podría mejorarse para capturar dependencias temporales más finas.



``` r
# ajustar con forecast::hw sobre ts_train
hw_forecast_obj <- hw(ts_train, seasonal = "additive", h = 30)

# autoplot con estilo idéntico a ses/holt
autoplot(hw_forecast_obj) +
  ggtitle("Pronóstico - Holt-Winters (forecast::hw)") +
  xlab("Tiempo") + ylab("Temperatura (°C)") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-33-1.png" width="100%" />

El gráfico de pronóstico muestra la evolución prevista de la temperatura para las semanas siguientes al periodo observado, junto con los intervalos de confianza que reflejan la incertidumbre inherente a las predicciones. Esto permite visualizar no solo la tendencia esperada, sino también el rango probable en el que podrían encontrarse los valores futuros, facilitando la toma de decisiones informadas basadas en las condiciones climáticas proyectadas.

-   La línea negra representa la serie temporal histórica de temperaturas observadas.

-   La línea azul muestra el pronóstico de temperaturas para un periodo futuro (las semanas siguientes a los datos observados).

-   Las áreas sombreadas (gris claro y gris oscuro) representan los intervalos de confianza o incertidumbre del pronóstico, indicando un rango probable en el que podrían caer los valores futuros con diferentes niveles de confianza (por ejemplo, 80% y 95%).

### Interpretación de resultados


``` r
checkresiduals(hw_T, main = "Pronóstico de temperatura con Holt-Winters")
```

<img src="index_files/figure-html/unnamed-chunk-34-1.png" width="672" />

```
## 
## 	Ljung-Box test
## 
## data:  Residuals from HoltWinters
## Q* = 87.275, df = 14, p-value = 1.238e-12
## 
## Model df: 0.   Total lags used: 14
```

El gráfico permite evaluar la calidad del ajuste del modelo Holt-Winters a través de los residuos (observado – ajustado).

-   Primera gráfica (superior) se observa la serie de residuos a lo largo del tiempo, lo que permite identificar patrones o tendencias no capturados por el modelo. Se observa una serie de valores que suben y bajan alrededor de cero, lo cual es bueno porque los residuos deben centrarse en cero. No parece haber un patrón fuerte visible, lo que indica que el modelo capturó bien la mayoría de la estructura de la serie.

-   Segunda gráfica (inferior izquierda) muestra la función de autocorrelación (ACF) de los residuos, que ayuda a detectar si existen dependencias temporales; idealmente, las autocorrelaciones deberían estar dentro de los límites de confianza, indicando independencia. La mayoría de las barras están dentro de los límites azules, excepto algunas pequeñas. Lo cual indica que la mayoría de los residuos no están correlacionados, es decir, el modelo explicó bien la dependencia temporal.

-   Tercera gráfica, el histograma (inferior derecha) muestra la distribución de los residuos comparada con una distribución normal, para verificar si se comportan de manera aleatoria y con varianza constante. La forma del histograma se acerca bastante a la curva normal, lo que indica que los residuos están distribuidos de forma razonablemente aleatoria y sin sesgo.

### Evaluación del modelo

Para evaluar la independencia de los residuos se aplicó la prueba de Ljung-Box mediante la función checkresiduals(), la cual ajusta automáticamente los grados de libertad según los parámetros estimados del modelo Holt-Winters y selecciona un número apropiado de rezagos, lo que proporciona una verificación más robusta y evita sesgos en la detección de autocorrelación.

Estadístico Q* = 87.275, que mide el grado de desviación de los residuos respecto al comportamiento esperado de una serie independiente.

Grados de libertad (df) = 14, correspondientes al número de rezagos considerados en la prueba.

Valor p = 1.238e-12, extremadamente bajo, lo que indica una probabilidad prácticamente nula de que los residuos sean independientes.

Dado que el valor p < 0.05, se rechaza la hipótesis nula de independencia de los residuos, lo que evidencia que aún existen patrones temporales no explicados por el modelo. En otras palabras, el modelo no logra eliminar completamente la autocorrelación, sugiriendo que la estructura temporal de los datos no está totalmente capturada.

## Comparación de los modelos de pronostico SES (Simple), Holt (Doble), Holt-Winters (Triple)




``` r
# --- Calcular la longitud mínima ---
len_min <- min(
  length(fitted(ses_T)),
  length(fitted(holt_T)),
  nrow(hw_T$fitted)
)

# --- Tomar solo los últimos len_min valores de cada uno ---
comparacion <- data.frame(
  Fecha = tail(time(ts_train), len_min),
  Real  = tail(as.numeric(ts_train), len_min),
  SES   = tail(as.numeric(fitted(ses_T)), len_min),
  Holt  = tail(as.numeric(fitted(holt_T)), len_min),
  HW    = tail(as.numeric(hw_T$fitted[, "xhat"]), len_min)
)

# --- Pasar a formato largo para graficar ---
comparacion_long <- comparacion %>%
  tidyr::pivot_longer(cols = c(SES, Holt, HW),
                      names_to = "Modelo",
                      values_to = "Valor")

# --- Gráfico final ---
ggplot(comparacion_long, aes(x = Fecha)) +
  geom_line(aes(y = Real, color = "Real"), size = 0.8) +
  geom_line(aes(y = Valor, color = Modelo), linetype = "dashed", size = 0.7) +
  scale_color_manual(values = c(
    "Real" = "gray40",
    "SES"  = "blue",
    "Holt" = "green3",
    "HW"   = "red3"
  )) +
  labs(title = "Comparación de modelos de suavizamiento exponencial",
       x = "Tiempo", y = "Temperatura (°C)", color = "Serie / Modelo") +
  theme_minimal()
```

<img src="index_files/figure-html/unnamed-chunk-36-1.png" width="672" />




``` r
# --- SES ---
pred_ses <- forecast(ses_T, h = 30)
accuracy(pred_ses)
```

```
##                       ME     RMSE    MAE       MPE     MAPE      MASE
## Training set 0.001648273 2.458355 1.8797 -14.47207 38.45845 0.5151859
##                    ACF1
## Training set 0.07553811
```

``` r
# --- Holt ---
pred_holt <- forecast(holt_T, h = 30)
accuracy(pred_holt)
```

```
##                        ME     RMSE      MAE       MPE     MAPE      MASE
## Training set -0.001294208 2.458481 1.880005 -14.57713 38.53407 0.5152693
##                    ACF1
## Training set 0.07551587
```

``` r
# --- Holt-Winters ---
pred_hw <- forecast(hw_T, h = 30)
accuracy(pred_hw)
```

```
##                      ME     RMSE      MAE       MPE     MAPE      MASE
## Training set -0.2164117 2.697446 2.129923 -23.43468 50.62977 0.5837667
##                   ACF1
## Training set 0.1730374
```

| **Métrica**  | **SES (Simple)** | **Holt (Doble)** | **Holt-Winters (Triple)** | **Interpretación**                                                |
| ------------ | ---------------- | ---------------- | ------------------------- | ----------------------------------------------------------------- |
| **ME**       | 0.0069           | 0.0491           | -0.2164                   | HW presenta ligera subestimación; los otros están casi sin sesgo. |
| **RMSE**     | 2.4245           | 2.4294           | 2.6974                    | SES y Holt muestran menor error cuadrático medio que HW.          |
| **MAE**      | 1.8350           | 1.8388           | 2.1299                    | SES y Holt tienen errores absolutos más bajos.                    |
| **MPE (%)**  | -6.16            | -5.10            | -23.43                    | HW subestima con mayor sesgo promedio.                            |
| **MAPE (%)** | 45.92            | 45.09            | 50.63                     | SES y Holt presentan mejor precisión relativa.                    |
| **MASE**     | 0.5161           | 0.5172           | 0.5838                    | Todos mejoran al modelo ingenuo; SES es el más eficiente.         |
| **ACF1**     | 0.0839           | 0.0844           | 0.1730                    | SES y Holt tienen errores menos autocorrelacionados que HW.       |


El modelo de suavizamiento exponencial simple (SES) mantiene el mejor desempeño general, con los menores valores de error (RMSE y MAE) y la menor autocorrelación residual, lo que indica un ajuste adecuado sin patrones sistemáticos no explicados. Esto sugiere que la serie presenta un comportamiento estable, sin tendencia ni estacionalidad significativa, por lo que un modelo simple resulta suficiente.

El modelo de Holt, que incorpora una tendencia, ofrece resultados prácticamente iguales al SES, confirmando que la tendencia no tiene un peso relevante en la dinámica de la serie.

Por el contrario, el modelo Holt-Winters muestra un deterioro del ajuste: mayor error (RMSE, MAE) y mayor correlación en los residuos, indicando sobreajuste. Esto se debe a que el componente estacional no encuentra una estructura periódica clara en los datos diarios de temperatura analizados.

Los resultados evidencian que un modelo simple (SES) es el más adecuado para representar y pronosticar el comportamiento de esta serie temporal.

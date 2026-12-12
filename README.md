# Actividad Final - Sistematización y Métodos Estadísticos

## Descripción del proyecto

El presente proyecto realiza un análisis estadístico de una base de datos de 90 participantes, considerando el nivel de actividad física, la calidad del sueño, la circunferencia abdominal y los niveles de glucosa en ayunas.

## Objetivo

Aplicar métodos estadísticos para analizar la relación entre la actividad física y algunos indicadores relacionados con la salud.

## Métodos estadísticos utilizados

- Prueba Chi-cuadrado de independencia.
- Análisis de varianza (ANOVA).
- Regresión lineal simple.

## Archivos del proyecto

- `datos_salud_actividad_fisica.csv`: base de datos utilizada.
- `datos_salud_actividad_fisica.xlsx`: archivo original de Excel.
- `Actividad_Final.qmd`: documento reproducible.
- `Actividad_Final.html`: informe generado.
- `Actividad_Final_files/`: archivos complementarios del informe.

## Paquetes de R

Para reproducir el análisis se utilizan:

```r
install.packages(c("tidyverse", "car", "lmtest"))
```

## Instrucciones para reproducir el análisis

1. Descargar el repositorio.
2. Abrir el archivo `Actividad_final_estadistica.Rproj` en RStudio.
3. Abrir `Actividad_Final.qmd`.
4. Verificar que los archivos de datos estén en la carpeta principal.
5. Presionar el botón Render para generar nuevamente el informe HTML.

## Resultados

El análisis incluye tablas descriptivas, pruebas estadísticas, evaluación de supuestos y gráficos relacionados con las preguntas de investigación.
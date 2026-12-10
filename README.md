# Uso diario de internet en España (ESS)

Proyecto grupal de análisis de datos de Estadística II (Universidad Francisco de Vitoria, diciembre de 2026). La pregunta de trabajo es:

> ¿Cómo varía el tiempo diario dedicado a internet entre las rondas 8 y 11 de la Encuesta Social Europea en España?

Grupo: Jaime Linares, Juan Rodríguez, Alejandro Gómez y Anuar Haddad.

## Archivos del proyecto

- **analisis_ess_internet.Rmd**: código reproducible. Limpieza de los microdatos, análisis exploratorio, ajuste de distribuciones, verificación de supuestos, contrastes con p-valores exactos e intervalos de confianza al 95 %, y conclusiones.
- **data/Datafile-subset.csv**: extracto ESS con 21.296 respuestas de España (rondas 1 a 11). Es el archivo de datos que lee el código.
- **data/Datafile-subset codebook.html**: documentación de las variables, rondas y ediciones incluidas.
- **presentacion/Presentacion_ESS.pdf**: diapositivas de la exposición (versión final). **presentacion/Presentacion_ESS.pptx** es la versión editable, con las notas del orador.
- **Guia del proyecto ESS internet.docx**: guía interna del grupo para preparar la defensa.

## Entregas

| Entrega | Archivos |
|---|---|
| Presentación (diapositivas) | `presentacion/Presentacion_ESS.pdf` |
| Código reproducible y datos | `analisis_ess_internet.Rmd` y `data/Datafile-subset.csv` |

## Alcance, objetivos e hipótesis

La variable sustantiva es **netustm**, minutos de uso de internet en un día típico. Hay respuestas analizables en las rondas 8 a 11; en las rondas 1 a 7 aparece vacía. La pregunta solo se formula a quienes usan internet la mayoría de los días o todos los días, así que los resultados describen a ese grupo, no a toda la población encuestada.

| Objetivo | Hipótesis | Prueba |
|---|---|---|
| OE1. ¿La distribución del tiempo de uso es igual en las cuatro rondas? | H1 (bilateral): H₀: F₈ = F₉ = F₁₀ = F₁₁ | Kruskal-Wallis (ANOVA de Welch como apoyo) |
| OE2. ¿Se usa más tiempo internet en la ronda 11 que en la 8? | H2 (unilateral derecha): H₀: θ₁₁,₈ = 0,5 | U de Mann-Whitney |
| OE3. ¿La proporción de respuestas válidas depende de la ronda? | H3 (independencia): H₀: p₈ = p₉ = p₁₀ = p₁₁ | χ² de independencia |

Nivel de significación: α = 0,05. El CSV no incluye edad ni sexo, así que las variables de control previstas (H4 y H5) no se pueden contrastar.

## Resultados principales

- Hay 5.861 respuestas válidas entre las rondas 8 y 11.
- La mediana pasa de 120 minutos (ronda 8) a 240 (ronda 11). La media ponderada con **anweight** es 218, 229, 325 y 282 minutos, con un pico en la ronda 10.
- **H1:** Kruskal-Wallis H(3) = 320,6, p = 3,5·10⁻⁶⁹, ε² = 0,054 (IC 95 % 0,044–0,066). La ANOVA de Welch llega a la misma conclusión: F(3; 3.156) = 93,4, p = 6,7·10⁻⁵⁸.
- **H2:** Mann-Whitney W = 1.152.940, p = 6,4·10⁻²⁰, r = 0,17 (IC 95 % 0,13–0,21). El desplazamiento estimado entre las rondas 11 y 8 es de 60 minutos (IC 95 % 40–60).
- **H3:** χ²(3) = 189,8, p = 6,8·10⁻⁴¹, V de Cramér = 0,16 (IC 95 % 0,13–0,18). Las respuestas válidas pasan del 66,2 % al 80,5 % (+14,2 puntos, IC 95 % 11,4–17,1).

Las tres hipótesis nulas se rechazan, pero los tamaños del efecto son pequeños. Las rondas son muestras transversales distintas, así que no permiten atribuir causalidad. En la ronda 10 España usó autocumplimentación (web y papel) por la COVID-19, en lugar de entrevista presencial, lo que obliga a comparar esa ronda con cautela.

## Cómo abrir el análisis

Los archivos de datos ya están en la carpeta **data/**. Abre **analisis_ess_internet.Rmd** en RStudio desde la carpeta raíz del proyecto y pulsa **Knit** para generar el informe HTML. El CSV también puede estar en la misma carpeta que el Rmd.

El análisis usa los paquetes `nortest` y `fitdistrplus`. Si falta alguno, el propio informe lo instala desde CRAN la primera vez.

## Datos ESS y atribución

El extracto y su codebook proceden del [ESS Data Portal](https://ess.sikt.no/en/series/321b06ad-1b98-4b7d-93ad-ca8a24e8788a). El codebook incluido identifica las ediciones y los DOI de las rondas utilizadas. Fuente: European Social Survey (ESS ERIC), datos integrados, rondas 1–11; extracto de España preparado para este proyecto.

Los datos ESS se publican bajo [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/), para usos no comerciales con atribución y compartir bajo la misma licencia. La documentación ESS se publica bajo [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Este trabajo no está respaldado por ESS ERIC ni por Sikt.

## Otras fuentes

- [Guía ESS sobre ponderaciones y diseño muestral](https://www.europeansocialsurvey.org/sites/default/files/2023-06/ESS_weighting_data_1_1.pdf)
- [ESS: información sobre España y el modo de recogida de la ronda 10](https://www.europeansocialsurvey.org/about/country-information/spain/spanish)

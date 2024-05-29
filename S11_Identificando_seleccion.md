# S11. Identificando loci bajo selección
29 de mayo, 2024

### Instalar VCFTOOLS
Para hacer el download, seguir las instrucciones:
https://github.com/vcftools/vcftools

### Datos:

Los datos están disponibles en Google Classroom.

La identidad de nuestros individuos y especies a las que pertenecen:

| Clado           | Especie      | Polbación/Raza | ID        | Identificador en nuestros datos |
|-----------------|--------------|----------------|-----------|---------------------------------|
| cydno/melpomene | *melpomene*  | *malleti*      | CJ16550   | H.melp.malleti.CJ16550          |
| cydno/melpomene | *melpomene*  | *malleti*      | CS21      | H.melp.malleti.CS21             |
| cydno/melpomene | *melpomene*  | *malleti*      | CS22      | H.melp.malleti.CS22             |
| cydno/melpomene | *melpomene*  | *malleti*      | CS24      | H.melp.malleti.CS24             |
| cydno/melpomene | *timareta*   | *florencia*    | CS2337    | H.tim.fln.CS2337                |
| cydno/melpomene | *timareta*   | *florencia*    | CS2341    | H.tim.fln.CS2341                |
| cydno/melpomene | *timareta*   | *florencia*    | CS2358    | H.tim.fln.CS2358                |
| cydno/melpomene | *timareta*   | *florencia*    | CS2359    | H.tim.fln.CS2359                |
| cydno/melpomene | *timareta*   | *thelxinoe*    | JM313     | H.tim.thx.JM313                 |
| cydno/melpomene | *timareta*   | *thelxinoe*    | JM57      | H.tim.thx.JM57                  |
| cydno/melpomene | *timareta*   | *thelxinoe*    | JM84      | H.tim.thx.JM84                  |
| cydno/melpomene | *timareta*   | *thelxinoe*    | JM86      | H.tim.thx.JM86                  |


![Arias et al., 2017](https://github.com/gsilvaarias/GenEvo_2024-1/blob/main/Imagenes/Distribution-of-Heliconius-timareta-subspecies-In-general-H-timareta-subspecies-form.png)

Ciertas regiones del genoma pueden mostrar procesos evolutivos interesantes. Vamos analisar el scaffold `Hmel218003o` que tiene el gen *optix* y estudiar las posibles diferencias.

Ve a [ensembl.lepbase.org](http://ensembl.lepbase.org/index.html) y haz click sobre *Heliconius melpomene melpomene*, Hmel2.5.

![McMillan et al. 2020 - DOI: 10.3389/fevo.2020.00221](https://github.com/gsilvaarias/GenEvo_2024-1/blob/main/Imagenes/optix.jpg)

Ejercício:
1. [ ] Hacer un PCA
2. [ ] Basado en el PCA, ¿Qué grupos de individuos se encuentran más cerca entre sí? Describe los patrones que observas.
3. [ ] Con vcftools, extraer la región: `Hmel218003o:705000-707000`, que rodea al gen *optix* y re-hacer el PCA solamente para esta región.
4. [ ] ¿Hay cambiado algo en relación al PCA anterior? ¿Cuales las posibles razones?

### Análisis poblacionales por sitios y ventanas

**Todas las tareas de este tutorial tienen requerimientos bajos de tiempo y recursos**

Vamos a usar el archivo `vcf` inicial para examinar la diversidad genómica en nuestras muestras. Recuerda que cada fila del archivo `vcf` describe una posición en el genoma de varias muestras y las columnas describen las llamadas de los alelos de cada individuo.

Analizar la diversidad genética nos permite describir las poblaciones y posiblemente la evidencia de algunos procesos de selección que estas hayan tenido en su historia natural.

Existen estrategias robustas para medir diversidad genética que nos permiten comparar qué tanta variedad hay en nuestras muestras y en qué lugares del genoma posiblemente están pasando cosas interesantes.

5. [ ] Responda: ¿Qué procesos pueden causar que algunas partes del genoma tengan más diversidad nucleotídica que otras en una población?

#### Índice de fijación: _F_<sub>ST</sub>

El índice de fijación _F_<sub>ST</sub> es una medida de separación entre grupos de individuos. En teoría _F_<sub>ST</sub> varía entre 0 y 1 en donde 0 representa la ausencia de distancia genética entre poblaciones, mientras que 1 significa que las poblaciones están totalmente separadas.

La diferenciación entre poblaciones puede variar a lo largo del genoma; dos poblaciones pueden ser casi idénticas en una región y tener una fuerte diferenciación en otra. Las regiones del genoma con evidencia de divergencia fuerte son interesantes; podrían potencialmente albergar genes que permitan a las poblaciones adaptarse a diferentes ambientes,
dependiendo de los alelos que tengan. En este caso la exploración de estos patrones a lo largo del genoma se vuelve interesante.

El estimado que usaremos está basado en el método de [Weir y Cockerham (1984)](https://www.jstor.org/stable/2408641). Este método esencialmente estima las varianzas genéticas entre poblaciones (P), individuos de una población (I) y genotipos de un individuo (G).

Utiliza `vcftools` con las opciones `--weir-fst-pop <archivo identidades>`. Revisa [la documentación de `vcftools`](https://vcftools.github.io/man_latest.html) para informarte sobre cómo comparar individuos de dos poblaciones. En teoría puedes estimar la estructura genética entre más de dos grupos pero la interpretación de los resultados se vuelve compleja, por eso vamos a comparar **pares de poblaciones**. Sin especificar ventanas, se calculará por sítio. Para ventanas, utilizar: `--fst-window-size <tamaño ventana>` y `--fst-window-step <tamaño paso>`. Podemos utilizar 2000 y 5000 respectivamente. Recuerda especificar un prefijo para tu archivo de salida con la opción `--out <prefijo>`.

> Para facilitar, crear 3 archivos, cada uno con el listado de individuos para cada población.

**Examine y graficar los resultados:**
Examina los archivos de texto que resultaron de estimar F<sub>ST</sub> por ventanas con `vcftools`.

6. [ ] Responda: ¿Qué información tiene el archivo (número y contenido de filas, columnas y encabezado)?

Graficar los resultados _F_<sub>ST</sub> es muy similar a como lo hicimos para π. Carga la librería `tidyverse` y los datos en `R`.

```
    ### limpia el ambiente de trabajo
    rm(list=ls())

    library(tidyverse)

    ### carga los datos
    fst_site <- read_tsv("archivo.weir.ventanas.fst")

    ### recuerda cargar las tres comparaciones

    ### mutate le agrega la columna COMP al dataframe fst_site
    ### la columna que agrega es "comparacion" repetida nrow(fst_site) veces
    fst_site <- mutate(fst_site, COMP=rep("comparacion", nrow(fst_site)))

    ### rbind une los datos de las tres comparaciones
    ### de forma vertical
    fst_todos <- rbind(fst_site1, fst_site2, fst_site3)

    ### Pintamos un grafico de puntos dandole colores diferentes a cada
    ### comparacion
    ggplot(data=fst_todos, aes(x=BIN_START, y=MEAN_FST, color=COMP)) +
      geom_point() + theme_bw() +
      labs(x="Posicion en Hmel218003o", y=expression("F"["ST"])) +
      facet_grid(COMP ~ .)
```

Responda:

7. [ ] ¿Puedes observar algún patrón?
8. [ ] Calcula versiones del estimado usando ventanas más grandes y más pequeñas a lo largo de `Hmel218003o`, usa por lo menos otros dos tamaños de ventana. ¿Qué observas cuando cambias el tamaño de ventana?

### Análisis sencillo de *outliers*

Existen muchísimos métodos para realizar pruebas de valores *outliers*. Algunos utilizan simulaciones coalescentes, otros utilizan la inferencia bayesiana para estimar la probabilidad posterior de que un SNP sea un valor atípico y, por lo tanto, esté supuestamente bajo selección.

Sin embargo, la forma más sencilla de detectar valores atípicos es utilizar la distribución empírica de _F_<sub>ST</sub> para buscar SNPS que superen un umbral arbitrario de diferenciación. Este método se ha utilizado bastante en la literatura, pero no está exento de advertencias. Normalmente, el umbral se fija en el percentil 95 o 99 de los datos empíricos.

Una vez más, podemos recurrir a R para hacerlo con bastante facilidad. En primer lugar, identifiquemos los umbrales de la distribución.

```
## selecionamos la comparación de interés
# identify the 95% percentile
my_threshold <- quantile(fst_site$MEAN_FST, 0.95, na.rm = T)

# make an outlier column in the data.frame
fst_site <- fst_site %>% mutate(outlier = ifelse(MEAN_FST > my_threshold, "outlier", "background"))

fst_site %>% group_by(outlier) %>% tally()

```

Ahora podemos graficar por *outliers* :)

9. [ ] ¿Qué conclusiones podemos obtener de este análisis de *outlier*?

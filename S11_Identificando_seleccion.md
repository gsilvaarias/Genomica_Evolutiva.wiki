# S11.1 Identificando loci bajo selección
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

Graficar los resultados _F_<sub>ST</sub>: 
Carga la librería `tidyverse` y los datos en `R`.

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



# S11.2 Identificando loci bajo selección mediante análisis de asociación
29 de mayo, 2024

## 1. Datos para la práctica

Esta práctica la realizaremos con datos simulados utilizando el programa [SLiM](https://messerlab.org/slim/). Específicamente realizaremos simulaciones de un modelo de dos poblaciones con flujo genético limitado. Estas dos poblaciones evolucionan bajo diferentes condiciones dando lugar a selección direccional hacia diferentes óptimos. Las dos condiciones seleccionan diferentes fenotipos, determinados por el efecto aditivo de múltiples loci. 

En esta simulación podemos definir exactamente el número de loci que determinan el rasgo fenotípico bajo selección. Este diseño, con un número fijo de loci de tamaños de efecto discretos, es común para los modelos de rasgos cuantitativos (QTL), por lo que vale la pena explorar este escenario evolutivo. Esta simulación está basada en la receta 13.3 del [manual de SLiM](https://github.com/MesserLab/SLiM/releases/download/v4.2.2/SLiM_Manual.pdf), para ver mas detalles del modelo puedes consultar la página 256.

- Abre `SLiMgui` en tu computador y copia el siguiente código en la ventana `Input Commands`
```c
// Keywords: migration, dispersal, QTL, quantitative trait loci

initialize() {
  initializeMutationRate(1e-6);
  
  // neutral mutations in non-coding regions
  initializeMutationType("m1", 0.5, "f", 0.0);
  initializeGenomicElementType("g1", m1, 1.0);
  
  // mutations representing alleles in QTLs
  scriptForQTLs = "if (runif(1) < 0.5) -1; else 1;";
  initializeMutationType("m2", 0.5, "s", scriptForQTLs);
  initializeGenomicElementType("g2", m2, 1.0);
  m2.convertToSubstitution = F;
  m2.mutationStackPolicy = "l";
  
  // set up our chromosome: 10 QTLs, surrounded by neutral regions
  defineConstant("C", 10);    // number of QTLs
  defineConstant("W", 1000);  // size of neutral buffer on each side
  pos = 0;
  q = NULL;
  
  for (i in 1:C)
  {
    initializeGenomicElement(g1, pos, pos + W-1);
    pos = pos + W;
    
    initializeGenomicElement(g2, pos, pos);
    q = c(q, pos);
    pos = pos + 1;
    
    initializeGenomicElement(g1, pos, pos + W-1);
    pos = pos + W;
  }
  
  defineConstant("Q", q);     // remember our QTL positions
  
  // we want the QTLs to be unlinked; build a recombination map for that
  rates = c(rep(c(1e-8, 0.5), C-1), 1e-8);
  ends = (repEach(Q + W, 2) + rep(c(0,1), C))[0:(C*2 - 2)];
  initializeRecombinationRate(rates, ends);
}
1 late() {
  sim.addSubpop("p1", 500);
  sim.addSubpop("p2", 500);
  
  // set up migration; comment these out for zero gene flow
  p1.setMigrationRates(p2, 0.01);
  p2.setMigrationRates(p1, 0.01);
  
  // optional: give m2 mutations to everyone, as standing variation
  g = sim.subpopulations.genomes;
  
  for (q in Q)
  {
    isPlus = asLogical(rbinom(size(g), 1, 0.5));
    g[isPlus].addNewMutation(m2, 1.0, q);
    g[!isPlus].addNewMutation(m2, -1.0, q);
  }
}
mutationEffect(m2) { return 1.0; }
1: late() {
  // evaluate and save the additive effects of QTLs
  for (subpop in c(p1,p2))
  {
    inds = subpop.individuals;
    phenotype = inds.sumOfMutationsOfType(m2);
    optimum = (subpop == p1 ? 10.0 else -10.0);
    inds.fitnessScaling = 1.0 + dnorm(optimum - phenotype, 0.0, 5.0);
    inds.tagF = phenotype;
  }
}
mateChoice() {
  phenotype = individual.tagF;
  others = sourceSubpop.individuals.tagF;
  return weights * dnorm(others, phenotype, 5.0);

}
2001 early() {
  // sample 50 individuals
  allIndividuals = sim.subpopulations.individuals;
  sampledIndividuals = sample(allIndividuals, 50);
    
  // Output population additive QTL-based phenotypes
  cat("Phenotypes -->" + "\n");
  cat(sampledIndividuals.tagF + ",");
  cat("\n" + "------------" + "\n");
  
  // Output QTL positions
  cat("Mutations positions -->" + "\n");
  cat(Q);
  cat("\n" + "------------" + "\n");
  
  // output vcf
  cat("Output sampled genomes in VCF format  -->" + "\n");
  g = sampledIndividuals.genomes;
  g.outputVCF(simplifyNucleotides=F);
}
```
Luego de correr la simulación va a aparecer en la ventana `Run Output` el texto con los datos fenotípicos, las posiciones de cada QTL y los datos genómicos simulados en formato **vcf**. Copia el fragmento de datos genómicos en un archivo de texto y guárdalo en tu carpeta de trabajo (en este tutorial asumiremos que tu archivo vcf se llama `out_10QTL.vcf`). 
**Importante:** Revisa que el archivo vcf mantenga el formato de separación de campos por tabulaciones.




## Análisis de asociación con Modelos Mixtos de Factores Latentes

Los modelos mixtos de factores latentes (LFMM, de Latent Fator Mixed Models) pertenecen a una amplia clase de modelos estadísticos de regresión que permiten probar asociaciones entre un conjunto multidimensional de variables de respuesta y un conjunto de variables de interés. Las variables de respuesta pueden incluir genotipos, niveles de metilación, niveles de expresión génica para n individuos. Las variables explicativas pueden representar la exposición ambiental o rasgos fenotípicos. Entonces son útiles en estudios de asociación incluyendo GWAS y GEA. Además los LFMM incluyen variables no observadas, denominadas *factores latentes*, que corrigen el modelo de los efectos de confusión debidos a la estructura de la población, entre otras posibles causas ocultas. 

Los LFMM se pueden implementar en los paquetes de **R** *lfmm*, *LEA* (Frichot et al. 2013), *sva* (Leek y Storey 2007) y *cate* (Wang et al. 2017). En este tutorial utilizaremos el paquete *lfmm*.

-> Para instalar la última versión de lfmm, utilice el repositorio de github. Adicionalmente utilizaremos el paquete *LEA* para hacer una análisis de estructura genética que permita decidir el número de *factores latentes* en el LFMM.

```r
## Para que los siguientes comandos funcionen correctamente 
## asegúrese de tener instalados los paquetes devtools y BiocManager.

## En caso que no estén instalados, puede instalarlos desde CRAN con los comandos:
## install.packages("devtools") 
## install.packages("BiocManager")

## En algunos casos el paquete foreach debe ser instalado antes de lfmm
install.packages("foreach")

devtools::install_github("bcm-uga/lfmm", dependencies = T)
devtools::install_github(repo="knausb/vcfR", dependencies = T)
BiocManager::install("LEA")
BiocManager::install("qvalue")
```

## 2. Cargar los paquetes
```r
library(lfmm)
library(LEA)
library(vcfR)
library(qvalue)
```

## 3. Análisis de estructura poblacional con LEA.

El paquete LEA de R implementa dos enfoques clásicos para la estimación de la estructura genética de la población: el análisis de componentes principales `pca` y el análisis de mezcla (admixture) utilizando la factorización de matrices no negativas dispersas `snmf`.

- Convertir el formato de los datos genómicos de VCF a lfmm.

```r
vcf2lfmm("out_10QTL.vcf", force = TRUE)
```

- Eliminar loci con alelos fijados (solo para el PCA). 

```r
SNP_data <- read.table("out_10QTL.lfmm", sep = " ")
SNP_data <- SNP_data[vapply(SNP_data, function(x) length(unique(x)) > 1, logical(1L))]
write.table(SNP_data, "out_10QTL_fix.lfmm", sep = " ",
            col.names = F, row.names = F, quote = F)
```

### 3.1. PCA

Analice el "screeplot" del porcentaje de varianza explicado por cada componente del PCA de los datos genéticos. El punto de quiebre es indicador del número de grupos genéticos (cluster) principales en los datos.
```r
SNP.pca = pca("out_10QTL_fix.lfmm", scale = TRUE)
SNP.tw = tracy.widom(SNP.pca)

# plot the percentage of variance explained by each component
plot(SNP.tw$percentage, pch = 19, col = "darkblue", cex = .8)
```


### 3.2 SNMF

El paquete LEA incluye la función `snmf()` de **R** que estima los coeficientes de mezcla individuales a partir de la matriz genotípica (Frichot et al., 2014). La función proporciona resultados muy parecidos a los de programas de agrupación bayesiana como STRUCTURE (Pritchard et al., 2000; François y Durand, 2010). Suponiendo K poblaciones ancestrales, la función `snmf()` calcula estimaciones por mínimos cuadrados de proporciones de ascendencia y frecuencias alélicas ancestrales (Frichot et al., 2014).

```r
SNP.snmf = snmf("out_10QTL.lfmm",
               K = 1:5,
               entropy = TRUE,
               repetitions = 2,
               project = "new")
```

- Graficar los datos de criterio de entropía cruzada para todas las ejecuciones de snmf.

```r
plot(SNP.snmf, col = "blue", pch = 19, cex = 1.2)
```
El criterio de entropía ayuda a elegir el número de poblaciones ancestrales que mejor explica los datos genotípicos (Alexander y Lange, 2011; Frichot et al., 2014). 

Aquí tenemos un claro mínimo en K = 2, lo que sugiere 2 grupos genéticos en los datos. A menudo, el gráfico muestra un patrón menos claro, y elegir el punto "codo" puede ser un buen enfoque. El número de poblaciones ancestrales está estrechamente relacionado con el número de componentes principales de los datos genómicos. Ambos números pueden ayudar a determinar el número de factores latentes al corregir los efectos de confusión debidos a la estructura de la población en los análisis de asociación con **lfmm**.

- Seleccionar la mejor ejecución para K = 2 grupos

```r
best = which.min(cross.entropy(SNP.snmf, K = 2))

my.colors <- c("tomato", "lightblue")

barchart(SNP.snmf, K = 2, run = best,
         border = NA, space = 0,
         col = my.colors,
         xlab = "Individuals",
         ylab = "Ancestry proportions",
         main = "Ancestry matrix") -> bp
axis(1, at = 1:length(bp$order),
     labels = bp$order, las=1,
     cex.axis = .4)
```
**Nota:** El objeto `bp` le muestra el orden de los individuos en el archivo vcf con respecto a la población a la que pertenecen (p1 y p2).


### 3.3. (Bonus) Exploración del genoma para la selección: pruebas de diferenciación de poblaciones

Los enfoques comunes para detectar loci atípicos de un fondo genómico se centran en los valores extremos del índice de fijación, _F_<sub>ST</sub>, entre loci. La función `snmf()` puede calcular índices de fijación cuando la población es genéticamente continua, cuando es difícil predefinir subpoblaciones y en presencia de individuos mezclados en la muestra (Martins et al., 2016). En el enfoque snmf, los estadísticos de diferenciación de la población se calculan a partir de coeficientes de ancestría obtenidos de un objeto snmf, y se devuelven valores p para todos los loci.

```r
p = snmf.pvalues(SNP.snmf,
                 entropy = TRUE,
                 ploidy = 2,
                 K = 2)
pvalues = p$pvalues
par(mfrow = c(2,1))
hist(pvalues, col = "orange")
plot(-log10(pvalues), pch = 19, col = "blue", cex = .5)
```

## 4. LFMM

El paquete R contiene dos funciones principales para estimar los parámetros de los LFMM: *ridge_lfmm* y *lasso_lfmm*. Las estimaciones ridge se basan en la minimización de un problema de mínimos cuadrados regularizados con una penalización L2. 

```r
SNP.data <- read.vcfR("out_10QTL.vcf")
SNP.data <- extract.gt(SNP.data, element = 'GT', as.numeric = TRUE)
SNP.data <- as.data.frame(t(SNP.data))
```

### 4.1. Estimación Ridge

Copie los datos de los fenotipos simulados en SLiM en el vector "phenotype" (los datos suministrados abajo son solo de ejemplo).
```r
phenotype <- c(8.0, 8.0, -12.0, -12.0, 8.0, -12.0, 8.0, 6.0, 8.0, 8.0, -12.0, -12.0, -12.0, -12.0, -12.0, 8.0, 8.0, 8.0, 8.0, 8.0, -12.0, -12.0, 8.0, 8.0, -12.0, -12.0, -12.0, -12.0, -12.0, 8.0, 8.0, 8.0, -12.0, -12.0, 8.0, 8.0, -12.0, 8.0, -12.0, 8.0, 8.0, -12.0, -12.0, -12.0, -12.0, -12.0, 8.0, 8.0, 8.0, 8.0)

SNP.lfmm.ridge <- lfmm_ridge(Y = SNP.data, 
                             X = phenotype,
                             K = 2)

## Perform association testing using the fitted model:
SNP.pv <- lfmm_test(Y = SNP.data, 
                X = phenotype, 
                lfmm = SNP.lfmm.ridge, 
                calibrate = "gif")
```

- Realice los histogramas de los valores p y p-ajustados:

```r
hist(SNP.pv$pvalue[,1], main="Unadjusted p-values")        
hist(SNP.pv$calibrated.pvalue[,1], main="Adjusted p-values")
```

- Calcule el número de SNP con FDR < 0.01%

```r
SNP.qv <- qvalue(SNP.pv$calibrated.pvalue)$qvalues
length(which(SNP.qv < 0.0001)) ## 
```

- Obtenga la lista de SNP con FDR < 0.01%

```r
sapply(strsplit(colnames(SNP.data)[which(SNP.qv < 0.0001)], "_"), `[`, 2) 
```

- Realice el Manhattan plot

```r
causal.set <- which(SNP.qv < 0.0001)

plot(-log10(SNP.qv),
     pch = 19,
     cex = .3,
     xlab = "SNP", ylab = "-Log q-value",
     col = "grey")

points(causal.set, 
       -log10(SNP.qv)[causal.set], 
       type = "h", 
        col = "blue")
```

- Ejercicio:

1. [ ] Realice el análisis de asociación Fenotipo-Genotipo con LFMM variando el número de QTL en la simulación de SLiM (ejemplo 10 y 100 QTLs). Analice y discute los resultados. 

2. [ ] Compare resultados de LFMM con la estrategia de análisis de _F_<sub>ST</sub> para sus datos simulados.

3. [ ] **Extra. Solo para viciados**. Qué otros parámetros en el modelo afectan los resultados de análisis de asociación. Experimente el análisis variando algunos de estos.







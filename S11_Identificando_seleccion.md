# S11 Simulación de Modelos con SLiM
25 de junio, 2025

## 1. Introducción: ¿Por qué simular la evolución? ¿Qué es SLiM?

Las simulaciones computacionales permiten explorar la dinámica de procesos evolutivos bajo condiciones conocidas, generando datos artificiales útiles para:

- Evaluar hipótesis sobre selección, deriva, recombinación y migración.
- Analizar la respuesta de estadísticas sumarias ante distintos parámetros evolutivos.
- Generar expectativas teóricas para contrastar patrones empíricos.
- Entrenar o validar métodos de inferencia (por ejemplo, basados en aprendizaje automático).

Ver revisiones del tema y artículos basados 100% en simulaciones:

- [Landguth, Cushman & Balkenhol. 2015. Simulation Modeling in Landscape Genetics. In Landscape Genetics (eds Balkenhol et al.)](https://doi.org/10.1002/9781118525258.ch06).
- [Johri, et al. 2021. The Impact of Purifying and Background Selection on the Inference of Population History: Problems and Prospects, Molecular Biology and Evolution 38(7):2986–3003](https://doi.org/10.1093/molbev/msab050).
- [Johri, et al. 2022. Recommendations for improving statistical inference in population genomics. PLoS Biol 20(5): e3001669](https://doi.org/10.1371/journal.pbio.3001669).
- [Marsh & Johri. 2024. Biases in ARG-Based Inference of Historical Population Size in Populations Experiencing Selection, Molecular Biology and Evolution 41(7): msae118](https://doi.org/10.1093/molbev/msae118).

**SLiM** (Selection on Linked Mutations) es un simulador *forward-in-time* ampliamente utilizado en genética de poblaciones y genómica evolutiva. Ofrece gran flexibilidad para modelar:

- Estructura poblacional.
- Mutaciones neutrales o seleccionadas.
- Genomas con recombinación heterogénea.
- Migración, cuellos de botella, expansión, selección espacial, entre otros.

SLiM incluye su propio lenguaje de programación (**Eidos**) y una interfaz gráfica (**SLiMgui**) para facilitar la edición, visualización y ejecución de modelos.

Recursos:

- [Haller &Messer. 2019. Evolutionary Modeling in SLiM 3 for Beginners, Molecular Biology and Evolution 36(5): 1101–1109](https://doi.org/10.1093/molbev/msy237).
- [Messer, P. W. (2013). SLiM: simulating evolution with selection and linkage. Genetics, 194(4), 1037-1039](https://doi.org/10.1534/genetics.113.152181).
- [Haller, B. C., & Messer, P. W. (2017). SLiM 2: flexible, interactive forward genetic simulations. Molecular biology and evolution, 34(1), 230-240.](https://doi.org/10.1093/molbev/msw211).
- [Haller, B. C., & Messer, P. W. (2019). SLiM 3: forward genetic simulations beyond the Wright–Fisher model. Molecular biology and evolution, 36(3), 632-637](https://doi.org/10.1093/molbev/msy228).
- [Haller, B. C., & Messer, P. W. (2023). SLiM 4: multispecies eco-evolutionary modeling. The American Naturalist, 201(5), E127-E139](https://doi.org/10.1086/723601).
- [Manual de SLiM](https://messerlab.org/slim/)
- Tutoriales adicionales: [SLiM on GitHub](https://github.com/MesserLab/SLiM)


---

## 2. Exploración del menú de recetas en SLiMgui

SLiMgui incluye una colección de **recetas** clasificadas por temática y complejidad. Estas recetas pueden usarse como punto de partida para construir modelos personalizados.

### Actividad

1. Abrir SLiMgui.
2. Ir a **File > Open Recipe...**
3. Explorar las distintas categorías de recetas disponibles.
4. Leer y analizar el código de al menos tres recetas distintas, enfocándose en:
   - Estructura del modelo.
   - Parámetros utilizados.
   - Visualización/Salida de resultados.

---

## 3. Simulación 1: Modelo neutral con dos poblaciones

### Objetivo

Simular dos poblaciones aisladas bajo un modelo neutral para analizar la dinámica de la deriva genética.

### Actividades

- Con base en las recetas disponibles crear/editar un modelo con dos poblaciones de tamaño constante.
- Simular distintas combinaciones de tamaños poblacionales (e.g. 100 vs. 1000).
- Exportar los datos en formato **VCF**.
- Calcular:
  - Diversidad nucleotídica (π)
  - F<sub>ST</sub> entre poblaciones
  - Análisis de estructura poblacional (e.g. PCA, ADMIXTURE)

### Preguntas guía

- ¿Qué efecto tiene el tamaño poblacional en la diversidad genética?
- ¿Qué nivel de diferenciación se espera entre poblaciones aisladas?
- ¿Cómo se interpretan estos resultados a la luz del modelo simulado?

---

## 4. Simulación 2: Barrido selectivo

### Objetivo

Explorar los efectos de un evento de selección positiva en un locus sobre el resto del genoma.

### Actividades

- Abrir una receta disponible en SLiMgui que modele un barrido selectivo (desde el menú **File > New Recipe...**).
- Modificar el coeficiente de selección (e.g. s = 0.01, 0.05, 0.1).
- Generar un archivo de salida en formato **VCF**.
- Realizar escaneos genómicos con:
  - π (diversidad local)
  - Tajima’s D
  - Densidad de mutaciones fijadas

### Preguntas guía

- ¿Cómo se manifiesta la huella del barrido selectivo?
- ¿Cómo afecta la intensidad de selección la forma de la señal?
- ¿Qué diferencias se observan entre regiones neutras y seleccionadas?

---

## 5. Simulación 3: Adaptación local en un modelo con estructura

### Objetivo

Modelar la evolución adaptativa local en un sistema con dos poblaciones conectadas por migración.

### Actividades

- Tomar el modelo neutral con dos poblaciones como punto de partida.
- Introducir una mutación beneficiosa en una población.
- Permitir migración moderada entre poblaciones (e.g. 1% por generación).
- Exportar resultados en formato **VCF** y **OSF (Output of Selected Features)**.
- Evaluar las frecuencias de polimorfismos bajo selección y neutrales.

### Análisis

- Aplicar escaneos genómicos:
  - π
  - Tajima’s D
  - F<sub>ST</sub> por ventana genómica
- Comparar patrones entre loci seleccionados y neutros.
- Evaluar si la señal de adaptación local es detectable bajo flujo génico.

### Preguntas guía

- ¿Cuáles son los efectos de la migración sobre la adaptación local?
- ¿Qué variables del modelo afectan la detectabilidad de la selección?
- ¿Cómo se diferencia esta señal de un barrido clásico?

---

## 6. Discusión Final

- Comparar las predicciones del modelo con los resultados obtenidos.
- Evaluar el poder de las estadísticas utilizadas para detectar procesos evolutivos.
- Discutir extensiones posibles: selección poligénica, escenarios espaciales, selección dependiente de la frecuencia, etc.

---

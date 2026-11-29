# Métricas y selección de ontologías de DBpedia Archivo para MatOnto y OBI

Estos archivos Excel recogen las métricas de dos versiones del corpus de DBpedia Archivo preparadas para el preentrenamiento continuo (CPT) en experimentos de descubrimiento de taxonomías. Cada versión se limpió por separado frente a su conjunto de prueba, MatOnto u OBI, para retirar las coincidencias detectadas con relaciones explícitas de subclase. Cada fila de `DetalleOntologías` representa un archivo Turtle de una ontología o un fragmento de ella.

## Archivos

| Archivo | Conjunto de prueba de referencia | Archivos o fragmentos | Métricas que puntúan |
| --- | --- | ---: | ---: |
| `full_clean_matonto_scored(1).xlsx` | MatOnto | 2.258 | 11 |
| `full_clean_obi_scored.xlsx` | OBI (Ontology for Biomedical Investigations) | 2.258 | 16 |

En ambos libros, `DetalleOntologías` contiene el ranking. MatOnto incluye además `ResumenSelección`, con los recuentos del filtrado de métricas. OBI incluye `ResumenporDominio` y `EstadísticasGenerales`, con agregados del corpus.

## Cómo leer `DetalleOntologías`

| Columnas | Contenido |
| --- | --- |
| `Dominio`, `Ontología`, `Archivo`, `RutaRelativa` | Identificación de la unidad del corpus y ubicación del archivo Turtle. |
| `NumTokensLlama32_3B` | Número de tokens del archivo con el tokenizador de LLaMA 3.2–3B. |
| Columnas de métricas sin sufijo | Valores originales por archivo. MatOnto conserva las 11 métricas que puntúan. OBI incluye también otros indicadores generales en la hoja de detalle. |
| `<métrica>__minmax` | Valor normalizado a la escala [0, 1] usando el mínimo y el máximo de la métrica en el corpus limpio correspondiente. |
| `<métrica>__oriented` | Valor normalizado en la dirección favorable. Para una asociación positiva se conserva el valor normalizado y para una negativa se utiliza su complemento respecto a 1. |
| `<métrica>__weighted` | Valor orientado multiplicado por la puntuación de asociación $a_j$ de la métrica. |
| `global_correlation_score` | Puntuación total del archivo. Se obtiene al sumar las columnas `__weighted` y dividir por la suma de los $a_j$ del dominio. |

## Criterio de asociación con F1

Primero se reduce la redundancia entre métricas a nivel de archivo eliminando de forma iterativa una métrica de los pares que superan $0,85$ en valor absoluto de la correlación de Pearson. Para cada métrica restante se calcula su media ponderada por tokens en cada uno de los diez subconjuntos aleatorios del dominio. Se correlaciona esa media con el F1 de descubrimiento de taxonomías obtenido tras una y dos épocas de CPT y el ajuste supervisado posterior.

Una métrica se conserva si sus cuatro coeficientes (Pearson y Spearman en cada época) son calculables, distintos de cero y comparten signo. La puntuación de asociación $a_j$ es la media de los valores absolutos de esos cuatro coeficientes. El peso efectivo en la puntuación total es $a_j$ dividido por la suma de los $a_j$ del dominio. La regla se aplica por separado a MatOnto y OBI, por lo que cada ranking utiliza sus propias métricas, direcciones y pesos.

En las tablas, **Dir.** indica el signo común, **r** es Pearson y **ρ** es Spearman. Los valores **p** son bilaterales y se presentan sin ajuste por comparaciones múltiples. La selección se basa en la consistencia del signo y admite asociaciones de cualquier magnitud, con independencia de sus valores **p**.

### MatOnto

| Métrica ontológica | Columna en Excel | Dir. | $a_j$ | r (ép. 1) | p de r (ép. 1) | ρ (ép. 1) | p de ρ (ép. 1) | r (ép. 2) | p de r (ép. 2) | ρ (ép. 2) | p de ρ (ép. 2) |
| --- | --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Proporción de bloques textuales únicos | `LogicalBlockUniquenessRatio` | + | 0,533 | 0,709 | 0,022 | 0,588 | 0,074 | 0,471 | 0,169 | 0,365 | 0,300 |
| Índice de Brunet | `BrunetIndex` | - | 0,479 | -0,348 | 0,325 | -0,006 | 0,987 | -0,771 | 0,009 | -0,790 | 0,007 |
| Proporción de hojas | `RatioLeafFanoutness` | + | 0,437 | 0,507 | 0,135 | 0,164 | 0,652 | 0,438 | 0,205 | 0,638 | 0,047 |
| Número de propiedades de datos inversamente funcionales | `NumInverseFunctionalDatatype` | + | 0,322 | 0,359 | 0,308 | 0,433 | 0,211 | 0,423 | 0,223 | 0,071 | 0,845 |
| Diversidad de vocabulario RDF/OWL | `VocabSpecificDiversity` | - | 0,313 | -0,586 | 0,075 | -0,406 | 0,244 | -0,200 | 0,579 | -0,061 | 0,868 |
| Número de propiedades con inversa | `NumPropsWithInverse` | - | 0,294 | -0,082 | 0,821 | -0,018 | 0,960 | -0,547 | 0,102 | -0,529 | 0,116 |
| Proporción de clases con equivalencias | `ER_EquivalenceRatio` | - | 0,286 | -0,130 | 0,721 | -0,249 | 0,489 | -0,523 | 0,121 | -0,243 | 0,498 |
| Densidad de vocabulario RDF/OWL | `VocabSpecificDensity` | - | 0,249 | -0,271 | 0,450 | -0,042 | 0,907 | -0,458 | 0,183 | -0,225 | 0,532 |
| Número de clases no vacías | `NumNonEmptyClasses` | - | 0,228 | -0,294 | 0,410 | -0,333 | 0,347 | -0,151 | 0,677 | -0,134 | 0,713 |
| Razón de relaciones inversas | `IRR_InverseRelationsRatio` | - | 0,200 | -0,029 | 0,936 | -0,115 | 0,751 | -0,429 | 0,216 | -0,225 | 0,532 |
| Proporción de clases con atributos | `ACR_AttributeClassRatio` | + | 0,122 | 0,042 | 0,908 | 0,091 | 0,803 | 0,251 | 0,484 | 0,103 | 0,776 |

### OBI

| Métrica ontológica | Columna en Excel | Dir. | $a_j$ | r (ép. 1) | p de r (ép. 1) | ρ (ép. 1) | p de ρ (ép. 1) | r (ép. 2) | p de r (ép. 2) | ρ (ép. 2) | p de ρ (ép. 2) |
| --- | --- | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Razón de relaciones inversas | `IRR_InverseRelationsRatio` | - | 0,609 | -0,707 | 0,022 | -0,697 | 0,025 | -0,328 | 0,355 | -0,705 | 0,023 |
| Número de clases con varios padres | `NumMultiParentClasses` | - | 0,516 | -0,766 | 0,010 | -0,782 | 0,008 | -0,192 | 0,595 | -0,322 | 0,364 |
| Proporción de clases con herencia múltiple | `Tangledness` | - | 0,466 | -0,674 | 0,032 | -0,794 | 0,006 | -0,074 | 0,838 | -0,322 | 0,364 |
| Número de propiedades de datos | `NumDatatypeProperties` | + | 0,403 | 0,481 | 0,160 | 0,273 | 0,446 | 0,222 | 0,538 | 0,638 | 0,047 |
| Proporción de clases con atributos | `ACR_AttributeClassRatio` | + | 0,402 | 0,226 | 0,530 | 0,164 | 0,652 | 0,472 | 0,169 | 0,748 | 0,013 |
| Media de relaciones no taxonómicas por clase | `NTR` | + | 0,396 | 0,332 | 0,348 | 0,346 | 0,328 | 0,175 | 0,629 | 0,730 | 0,017 |
| Anchura mínima | `MinBreadth` | + | 0,393 | 0,484 | 0,156 | 0,455 | 0,187 | 0,203 | 0,574 | 0,432 | 0,213 |
| Riqueza de atributos | `AR_AttributeRichness` | + | 0,386 | 0,444 | 0,199 | 0,370 | 0,293 | 0,222 | 0,539 | 0,511 | 0,132 |
| Media de subclases por clase | `SC` | - | 0,373 | -0,661 | 0,038 | -0,661 | 0,038 | -0,163 | 0,652 | -0,006 | 0,987 |
| Número de relaciones no taxonómicas | `PNonTaxonomic` | + | 0,358 | 0,444 | 0,198 | 0,249 | 0,489 | 0,076 | 0,835 | 0,663 | 0,037 |
| Media de propiedades asociadas | `AvgAi_Annotations` | + | 0,339 | 0,347 | 0,326 | 0,297 | 0,405 | 0,256 | 0,475 | 0,456 | 0,185 |
| Riqueza de relaciones | `RR_RelationshipRichness` | + | 0,318 | 0,348 | 0,324 | 0,115 | 0,751 | 0,304 | 0,393 | 0,505 | 0,137 |
| Número medio de caminos | `ANOP` | - | 0,226 | -0,337 | 0,341 | -0,346 | 0,328 | -0,068 | 0,851 | -0,152 | 0,675 |
| Proporción de clases con equivalencias | `ER_EquivalenceRatio` | - | 0,165 | -0,176 | 0,628 | -0,079 | 0,829 | -0,094 | 0,795 | -0,310 | 0,383 |
| Número de propiedades con inversa | `NumPropsWithInverse` | - | 0,160 | -0,038 | 0,916 | -0,079 | 0,829 | -0,335 | 0,344 | -0,189 | 0,602 |
| Profundidad máxima | `MaxDepth` | - | 0,144 | -0,197 | 0,586 | -0,152 | 0,676 | -0,065 | 0,859 | -0,164 | 0,651 |

En OBI, la riqueza de atributos tiene un $a_j$ de 0,386456 en el Excel, redondeado a 0,386 en la tabla.

## Cómo seleccionar los archivos mejor puntuados

1. Abre `DetalleOntologías` en el libro del dominio de interés. Las filas ya están ordenadas de mayor a menor por `global_correlation_score`.
2. Recorre el ranking desde la primera fila y utiliza `RutaRelativa` para localizar cada archivo Turtle en la versión filtrada del corpus que corresponda.
3. Si buscas un subconjunto con un presupuesto de tokens, acumula `NumTokensLlama32_3B` siguiendo ese orden hasta aproximarte al objetivo. Por ejemplo, para un *Top* 10 %, calcula el 10 % de los tokens totales del libro y selecciona los primeros archivos hasta acercarte a ese volumen. El porcentaje final puede variar porque se seleccionan archivos o fragmentos enteros.

Una puntuación más alta indica que las métricas del archivo se ajustan mejor a las características asociadas con un mayor F1 en el dominio correspondiente. Esta es la noción de calidad que utiliza el ranking para priorizar datos de CPT.


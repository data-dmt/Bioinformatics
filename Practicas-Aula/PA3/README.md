# Reconstrucción filogenética del género *Panthera*

Análisis reproducible de cinco taxones del género *Panthera* a partir del gen mitocondrial **COX1**. El proyecto compara dos métodos de reconstrucción filogenética basados en distancias: **UPGMA** (*Unweighted Pair Group Method with Arithmetic Mean*) y **Neighbor-Joining (NJ)**.

Todo el análisis se realiza en **un único notebook de Python**, desde la lectura de secuencias reales de GenBank hasta la construcción, validación y comparación de ambos árboles.

## Datos analizados

| Taxón | Accesión GenBank |
|---|---|
| *Panthera leo persica* (león asiático) | [`NC_018053.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_018053.1) |
| *Panthera tigris* (tigre) | [`NC_010642.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_010642.1) |
| *Panthera pardus* (leopardo) | [`NC_010641.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_010641.1) |
| *Panthera onca* (jaguar) | [`NC_022842.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_022842.1) |
| *Panthera uncia* (leopardo de las nieves) | [`NC_010638.1`](https://www.ncbi.nlm.nih.gov/nuccore/NC_010638.1) |

## Metodología

1. Extracción de las regiones codificantes (CDS) de **COX1** y validación de las secuencias.
2. Alineamiento global progresivo anclado a una secuencia de referencia.
3. Cálculo de la matriz de **distancias p** a partir de posiciones comparables.
4. Reconstrucción del árbol **UPGMA** y registro de sus fusiones.
5. Implementación de **Neighbor-Joining** con cálculo iterativo de la matriz Q y de las longitudes de rama.
6. Verificación de los algoritmos y comparación de las topologías, las ramas y su ajuste a las distancias observadas.

## Resultados

El alineamiento contiene **1554 columnas**. Para este conjunto de secuencias, UPGMA y NJ recuperan **topologías no enraizadas distintas**. Los árboles y las tablas se generan al ejecutar el notebook; su interpretación y limitaciones se desarrollan en la memoria.

![Comparación de árboles obtenidos con UPGMA y Neighbor-Joining](memoria/figuras/comparacion_arboles.png)

## Estructura del proyecto

```text
PA3/
├── Filogenia_Panthera_UPGMA_NJ.ipynb
├── README.md
├── requirements.txt
├── .gitignore
├── datos_panthera/
│   └── genbank/                 # Cinco registros GenBank (.gb)
└── memoria/
    ├── memoria_filogenia_panthera.tex
    ├── memoria_filogenia_panthera.pdf
    └── figuras/
        └── comparacion_arboles.png
```

La carpeta `resultados_panthera/` se crea automáticamente al ejecutar el notebook. Contiene tablas CSV, secuencias FASTA, árboles Newick, registros de iteraciones y figuras; no se versiona porque sus archivos pueden regenerarse.

## Instalación y ejecución

Requiere **Python 3.11 o posterior** y un entorno compatible con notebooks, como Visual Studio Code con las extensiones Python y Jupyter.

Desde la carpeta `PA3`, crea un entorno virtual e instala las dependencias:

```bash
python -m venv .venv
source .venv/bin/activate     # macOS / Linux
python -m pip install -r requirements.txt
```

Abre `Filogenia_Panthera_UPGMA_NJ.ipynb`, selecciona el intérprete de `.venv` como kernel y ejecuta las celdas **en orden**. Es importante abrir la carpeta `PA3` como directorio de trabajo, ya que el notebook usa rutas relativas.

**No es necesaria conexión a Internet para ejecutar el análisis**: los registros GenBank ya están incluidos en `datos_panthera/genbank/`.

## Documentación

- [Memoria técnica en PDF](memoria/memoria_filogenia_panthera.pdf)
- [Fuente de la memoria en LaTeX](memoria/memoria_filogenia_panthera.tex)
- [Notebook del análisis](Filogenia_Panthera_UPGMA_NJ.ipynb)

## Alcance y procedencia

La inferencia utiliza **un único gen mitocondrial** y distancias p sin corrección por sustituciones múltiples. UPGMA presupone un reloj molecular estricto; NJ no lo requiere. Por tanto, los árboles representan hipótesis obtenidas mediante estos métodos, no una filogenia definitiva de las especies.

Las etapas de extracción de COX1, alineamiento y UPGMA adaptan un [ejemplo de análisis filogenético publicado](https://mltechdrawer.github.io/BIO-BIOTEC/bloque2_analisis_secuencias/teoria/filogenetica/). El algoritmo NJ, sus pruebas y la comparación entre métodos se desarrollan en el notebook; Biopython se utiliza como referencia independiente para su validación.

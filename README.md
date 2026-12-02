# Frecuencia Porcentual de Números Aleatorios en Python

Cuaderno de Jupyter (`Python 3`) que genera `100` números enteros aleatorios en el rango de `1` a `20`, contabiliza cuántas veces aparece cada valor y muestra su porcentaje de aparición junto con la suma total de ocurrencias.

## Tecnologías
- Python 3 (Jupyter Notebook)
- Librería estándar de Python (`random`)

## Estructura del proyecto
```text
├── porcentaje_aleatorios.ipynb
└── README.md
```
## Funcionamiento
- Generación y conteo:Crea una lista de 100 enteros aleatorios entre 1 y 20 (random.randint(1, 20)) y acumula su frecuencia en un arreglo contador de tamaño 21 indexado por valor.
- Reporte porcentual: Recorre los valores con contador[i] > 0 para imprimir el porcentaje mostrado (equivalente a la frecuencia en una muestra de 100 elementos) y calcula la suma acumulada (total) para verificar que el conteo total sume 100.

## Ejecución
- Clona o descarga Porcentaje de repeticion.ipynb en un directorio.
- Abre el cuaderno en Jupyter Notebook, JupyterLab o Visual Studio Code con un kernel de Python 3.
- Ejecuta las celdas de código en orden para generar la lista aleatoria y ver los porcentajes.

## Autor
Angel Kenneth Sánchez Sandoval

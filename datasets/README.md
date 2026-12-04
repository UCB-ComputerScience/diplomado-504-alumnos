# Datasets

Cada archivo de esta carpeta lleva una nota con su **origen** (por ejemplo, una fuente pública con su enlace) o, si los datos fueron inventados para la clase, la etiqueta **Ejemplo ficticio**.

## Sesión 1 — `s01_cafe_andino.csv`

**Origen: Ejemplo ficticio.** Los datos fueron inventados para la clase; no corresponden a una empresa real.

**Caso.** Café Andino S.R.L., una cafetería de especialidad de Sucre, evalúa abrir una sucursal en Santa Cruz de la Sierra. Tiene tres alternativas (sucursal grande, sucursal pequeña o no abrir y quedarse en delivery) y tres escenarios de demanda (pesimista, base y optimista).

Los pagos son la **ganancia neta a tres años, en miles de bolivianos**, y **ya tienen restada la inversión**. Así, −400 no son 400 bolivianos: son una pérdida de **Bs 400.000**.

**Inversión inicial:** A1 (sucursal grande) Bs 1.200.000; A2 (sucursal pequeña) Bs 500.000; A3 (delivery) Bs 150.000. El 1,2 millones es el costo de abrir A1, no un tope de inversión.

**De dónde salen los números** (cifras redondeadas). Fórmula: ganancia neta a 3 años = 3 × utilidad anual − inversión.

| Alternativa | Inversión (miles de Bs) | Utilidad anual (P / B / O) | Cómo se calcula (ejemplo) | Ganancia neta (P / B / O) |
| :--- | ---: | :--- | :--- | :--- |
| A1 · Sucursal grande | 1.200 | 267 / 500 / 700 | 3 × 267 ≈ 800 − 1.200 = −400 | −400 / 300 / 900 |
| A2 · Sucursal pequeña | 500 | 133 / 250 / 333 | 3 × 133 ≈ 400 − 500 = −100 | −100 / 250 / 500 |
| A3 · No abrir (delivery) | 150 | 67 / 90 / 117 | 3 × 117 ≈ 350 − 150 = 200 | 50 / 120 / 200 |

En un caso real, la utilidad anual saldría de las ventas (clientes por día × ticket × días abiertos) menos los costos. Las probabilidades saldrían de datos, de un estudio de mercado o del juicio de expertos. Aquí las cifras son un Ejemplo ficticio; la lógica sí se puede reutilizar. El archivo CSV solo trae la matriz de pagos (lo que usan los criterios); este desglose queda documentado aquí y en el notebook.

El notebook de la Sesión 1 carga este archivo por defecto desde el repositorio público de los estudiantes. Si no hay conexión, busca una copia local y, si tampoco está, usa la tabla que viene escrita en el propio notebook.

### Formato (se puede editar en Excel)

- Las líneas que empiezan con `#` son notas: nombre del caso, origen, unidad y el valor de α de Hurwicz. Excel las ignora al abrir el archivo como tabla; el notebook sí las lee.
- La primera fila de datos es el encabezado: `alternativa` y los nombres de los escenarios.
- La fila `probabilidad` indica la probabilidad de cada escenario. Esas tres (o más) cifras deben sumar 1.
- Las filas siguientes son los pagos de cada alternativa.

| alternativa | Pesimista | Base | Optimista |
| :--- | ---: | ---: | ---: |
| probabilidad | 0,30 | 0,50 | 0,20 |
| A1 · Sucursal grande | −400 | 300 | 900 |
| A2 · Sucursal pequeña | −100 | 250 | 500 |
| A3 · No abrir (delivery) | 50 | 120 | 200 |

Para usarlo en otro proyecto: ábrelo en Excel, cambia los nombres y los números, y guárdalo otra vez como CSV (o como Excel, con la misma disposición). Luego, en el notebook, elige la opción de subir archivo o indica la ruta de tu copia.

URL pública (cuando el archivo ya está publicado):

<https://raw.githubusercontent.com/UCB-ComputerScience/diplomado-504-alumnos/main/datasets/s01_cafe_andino.csv>

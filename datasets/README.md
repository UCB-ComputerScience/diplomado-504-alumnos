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

## Sesión 2 — `s02_proveedores.csv` y `s02_dulceria_arbol.csv`

**Origen: Ejemplo ficticio.** Los datos fueron inventados para la clase; no corresponden a una empresa real.

**Caso.** Dulcería Andina S.R.L., una fábrica de chocolates de Sucre, elige el proveedor de cacao del año. Hay dos archivos: uno para la **herramienta A** (el árbol de decisión) y otro para la **herramienta B** (clasificar proveedores).

### `s02_dulceria_arbol.csv` — el árbol de decisión

El pago es la **ganancia neta anual, en miles de bolivianos**. Con probabilidad 0,70 el abastecimiento es normal y con 0,30 hay una disrupción (lluvias, bloqueos). Tres alternativas: **A** cooperativa local Alto Beni (si hay disrupción, una segunda decisión: compra de emergencia o esperar), **B** Importadora Andes y **C** contrato mixto 60/40. Resultado: valor esperado A 500, B 464, C 491.

Cada fila es un **nodo** del árbol:

| Columna | Qué contiene |
| :--- | :--- |
| `nodo` | Nombre corto y único (`D1`, `A`, `A1`…). |
| `tipo` | `decision` (tú eliges), `azar` (lo decide el entorno) o `final` (aquí termina el camino). |
| `viene_de` | El nodo del que sale esta rama. La raíz lo deja vacío y tiene que ser una `decision`. |
| `rama` | El nombre de la rama que llega a este nodo (la alternativa o lo que ocurre). |
| `probabilidad` | Solo para las ramas que salen de un nodo de `azar`; las de un mismo nodo suman 1. Se admite `0.30`, `0,30` o `30 %`. |
| `pago` | Solo para los nodos `final`. Más alto es mejor (ganancias); el signo menos indica pérdida. |

- Las líneas que empiezan con `#` son notas: `caso`, `origen`, `unidad`, `descripcion_pago` y `evento_clave` (el hecho incierto cuya probabilidad se analiza: aquí, «Disrupción»). Excel las ignora; el notebook las lee.
- Para usarlo en otro proyecto: ábrelo en Excel, cambia nodos, ramas, probabilidades y pagos, y guárdalo otra vez como CSV (o como Excel, con la misma disposición). Luego, en el notebook, elige `FUENTE_A = "subir"`.

### `s02_proveedores.csv` — 300 proveedores para el clasificador

Cada fila es un proveedor que ya conocemos; la última columna dice si **incumplió** en el último año. Generado con una semilla fija (`numpy.random.default_rng(42)`), así que es siempre el mismo. Incumplieron 146 de 300 (48,7 %).

| Columna | Qué contiene |
| :--- | :--- |
| `pct_a_tiempo` | Porcentaje de entregas a tiempo (60 a 100). |
| `dias_entrega` | Días que tarda en entregar (3 a 20). |
| `distancia_km` | Distancia al proveedor, en km (50 a 1 200). |
| `certificado` | 1 si tiene certificación de calidad, 0 si no. |
| `anios_relacion` | Años que lleva trabajando con la empresa (0 a 10). |
| `incumple` | **Columna objetivo.** 1 si incumplió, 0 si cumplió. |

Para usarlo con tus propios datos (clientes, créditos, proveedores reales): una fila por caso, una fila de encabezado, las variables numéricas (las de texto se convierten solas en columnas 0/1) y una columna objetivo con **dos valores**. En el notebook se cambian `OBJETIVO` y `CLASE_POSITIVA`, y `FUENTE_B = "subir"`.

URLs públicas (cuando los archivos ya están publicados):

- <https://raw.githubusercontent.com/UCB-ComputerScience/diplomado-504-alumnos/main/datasets/s02_proveedores.csv>
- <https://raw.githubusercontent.com/UCB-ComputerScience/diplomado-504-alumnos/main/datasets/s02_dulceria_arbol.csv>

Los notebooks de la Sesión 2 cargan estos archivos por defecto desde el repositorio público de los estudiantes. Si no hay conexión, buscan una copia local y, si tampoco está, usan una tabla escrita en el propio notebook.

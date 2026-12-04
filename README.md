# Módulo 504 — Toma de Decisiones con Enfoque Cuantitativo

**Diplomado en Toma de Decisiones Basada en Datos (DTDD)**  
Universidad Católica Boliviana “San Pablo” · Unidad Académica Sucre

**Docente:** Mauricio Arancibia

Material de clase para los estudiantes: presentaciones en PDF, notebooks de práctica y, cuando corresponda, los datos de cada sesión.

## Calendario

Ocho sesiones de 3 horas, dos días por semana, más una sesión introductoria.

| Sesión | Fecha | Tema | Evaluación |
| :--- | :--- | :--- | :--- |
| 0 | — | Introducción al módulo | — |
| 1 | Lun 24/08/2026 | Decisiones bajo incertidumbre | — |
| 2 | Jue 27/08/2026 | Árboles de decisión | — |
| 3 | Lun 31/08/2026 | Monte Carlo | — |
| 4 | Jue 03/09/2026 | Modelos supervisados | Entrega 1 (20 %) |
| 5 | Lun 07/09/2026 | Modelos predictivos | — |
| 6 | Jue 10/09/2026 | Optimización | — |
| 7 | Lun 14/09/2026 | KPIs y dashboards | Entrega 2 (30 %) |
| 8 | Vie 18/09/2026 | Taller integrador y ética | Final (50 %) |

Las sesiones que aún no están publicadas tienen un `README.md` con la fecha y el tema, marcado como *Próximamente*.

## Organización

Cada sesión vive en su carpeta `sesion-N/`:

- `slides/` — presentación en PDF
- `notebooks/` — notebook de la sesión, con espacios (`# TU CÓDIGO AQUÍ`) para el taller y los ejercicios
- `datos/` — archivos de datos cuando la sesión los use

En la Sesión 0 no hay notebook. En la Sesión 1 no hay CSV: los datos del caso están definidos en el notebook y están marcados como *Ejemplo ficticio*.

## Cómo abrir los notebooks

### En Google Colab

Haz clic en el botón y trabaja sobre una copia (`Archivo → Guardar una copia en Drive`):

| Sesión | Notebook |
| :--- | :--- |
| 1. Decisiones bajo incertidumbre | [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/UCB-ComputerScience/diplomado-504-alumnos/blob/main/sesion-1/notebooks/S1_Decisiones_incertidumbre_ALUMNO.ipynb) |

### En Jupyter (local)

```bash
git clone https://github.com/UCB-ComputerScience/diplomado-504-alumnos.git
cd diplomado-504-alumnos
python -m venv .venv
source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Abre, por ejemplo, `sesion-1/notebooks/S1_Decisiones_incertidumbre_ALUMNO.ipynb`. Ejecuta las celdas en orden, de arriba hacia abajo.

## Requisitos

- Python 3.10 o superior
- Paquetes listados en `requirements.txt`:
  - `numpy`
  - `pandas`
  - `matplotlib`
  - `scipy`
  - `scikit-learn`

En Google Colab estos paquetes ya vienen instalados. En un entorno local basta con `pip install -r requirements.txt`.

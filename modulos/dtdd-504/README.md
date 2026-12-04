# Módulo 504 — Toma de Decisiones con Enfoque Cuantitativo

**Diplomado en Toma de Decisiones Basada en Datos**
Universidad Católica Boliviana “San Pablo” · Unidad Académica Sucre

**Docente:** Mauricio Arancibia

Este es el material de la clase para los estudiantes. Aquí están las presentaciones en PDF y los cuadernos de práctica. No hace falta instalar programas en tu computador: las presentaciones se abren en el navegador y los cuadernos se pueden usar en Google Colab, con tu cuenta de Google.

El módulo se cursa del **24 de agosto al 18 de septiembre de 2026**, en ocho sesiones de tres horas (dos días por semana), más una introducción breve (Sesión 0) al inicio de la primera clase.

## Calendario

| Sesión | Fecha | Tema | Evaluación |
| :--- | :--- | :--- | :--- |
| 0 | Al inicio de la Sesión 1 | Introducción al módulo | — |
| 1 | Lunes 24/08/2026 | Decisiones bajo incertidumbre y el rol del dato | — |
| 2 | Jueves 27/08/2026 | Árboles de decisión | — |
| 3 | Lunes 31/08/2026 | Simulación de Monte Carlo | — |
| 4 | Jueves 03/09/2026 | Modelos supervisados | Entrega 1 (20 %) |
| 5 | Lunes 07/09/2026 | Modelos predictivos | — |
| 6 | Jueves 10/09/2026 | Optimización | — |
| 7 | Lunes 14/09/2026 | KPIs y dashboards | Entrega 2 (30 %) |
| 8 | Viernes 18/09/2026 | Taller integrador y ética | Proyecto final (50 %) |

Las sesiones que todavía no tienen material publicado aparecen más abajo como *Próximamente*.

## Presentaciones (slides)

Haz clic en **Ver presentación** para abrir el PDF de la clase (se abre en GitHub; si quieres descargarlo, usa el botón de descarga de esa página).

- Sesión 0 — Introducción al módulo: [Ver presentación](https://github.com/UCB-ComputerScience/diplomado-504-alumnos/blob/main/modulos/dtdd-504/slides/s00/Modulo504_Sesion0_Introduccion.pdf)
- Sesión 1 — Decisiones bajo incertidumbre: [Ver presentación](https://github.com/UCB-ComputerScience/diplomado-504-alumnos/blob/main/modulos/dtdd-504/slides/s01/Modulo504_Sesion1_Decisiones_incertidumbre.pdf)
- Sesiones 2 a 8: *Próximamente*

También puedes entrar a la carpeta [`slides/`](slides/).

## Notebooks de cada sesión

Un *notebook* es un cuaderno de práctica: combina explicaciones y espacio para escribir y ejecutar código, un paso a la vez. La versión de esta carpeta es la del alumno: la demostración de la clase viene completa, y el taller y los ejercicios tienen espacios para que tú los completes.

### Sesión 1 — Decisiones bajo incertidumbre

[![Abrir en Google Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/UCB-ComputerScience/diplomado-504-alumnos/blob/main/modulos/dtdd-504/notebooks/s01/S1_Decisiones_incertidumbre_ALUMNO.ipynb)

- Presentación: [Ver presentación](https://github.com/UCB-ComputerScience/diplomado-504-alumnos/blob/main/modulos/dtdd-504/slides/s01/Modulo504_Sesion1_Decisiones_incertidumbre.pdf)
- Ficha de la sesión: [sesiones/s01.md](sesiones/s01.md)

### Sesiones 2 a 8

*Próximamente.* Cuando se publiquen, aquí aparecerá el botón para abrir cada notebook en Google Colab y el enlace a su presentación.

## Cómo usar Google Colab en 3 pasos

No hace falta instalar Python ni ningún programa.

1. Haz clic en el botón **Abrir en Google Colab** de la sesión.
2. Si te lo pide, inicia sesión con tu cuenta de Google.
3. En el menú superior, elige **Archivo → Guardar una copia en Drive**. A partir de ese momento trabajas sobre *tu* copia (la original del curso no se modifica).

Para ejecutar una celda, selecciónala y pulsa **Mayús+Enter** (o el botón de play a la izquierda de la celda). Si quieres correr todo el cuaderno de una vez: **Entorno de ejecución → Ejecutar todo**.

Trabaja las celdas de arriba hacia abajo. En el taller y en los ejercicios busca las marcas `# TU CÓDIGO AQUÍ` y escribe ahí tu solución.

## Evaluaciones

No hay exámenes teóricos. La nota se arma con tres trabajos. La nota mínima de aprobación es 70/100.

| Trabajo | Ponderación | Fecha |
| :--- | ---: | :--- |
| Entrega 1: Análisis de riesgo | 20 % | Jueves 3 de septiembre de 2026 (Sesión 4) |
| Entrega 2: Modelo predictivo y dashboard | 30 % | Lunes 14 de septiembre de 2026 (Sesión 7) |
| Proyecto integrador final | 50 % | Viernes 18 de septiembre de 2026 (Sesión 8) |

Los enunciados y las rúbricas (por ahora en versión preliminar) están en la carpeta [`evaluaciones/`](evaluaciones/).

## Documentos del módulo

- [Programa del módulo (PDF)](documentos/Programa_DTDD504.pdf)
- [Bibliografía y recursos](documentos/bibliografia.md)

## Para usuarios avanzados

Si prefieres trabajar en tu computador con Jupyter, en lugar de Colab:

```bash
git clone https://github.com/UCB-ComputerScience/diplomado-504-alumnos.git
cd diplomado-504-alumnos
python -m venv .venv
source .venv/bin/activate   # en Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook
```

Abre, por ejemplo, `modulos/dtdd-504/notebooks/s01/S1_Decisiones_incertidumbre_ALUMNO.ipynb`. Los paquetes necesarios son `numpy`, `pandas`, `matplotlib`, `scipy` y `scikit-learn` (están listados en `requirements.txt`). En Colab ya vienen instalados.

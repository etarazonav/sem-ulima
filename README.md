# Modelos de ecuaciones estructurales (SEM) con R

Material del curso de capacitación docente **Modelos de ecuaciones estructurales con R**, Universidad de Lima.

**Profesor:** Enver G. Tarazona Vargas

## De qué trata el curso

Los modelos de ecuaciones estructurales (SEM) permiten estudiar relaciones entre constructos que no se observan directamente, como la satisfacción, la confianza o la lealtad, y que se miden con varios ítems de un cuestionario. El curso combina la notación formal de los SEM con su estimación en R mediante el paquete [`lavaan`](https://lavaan.ugent.be/), y trabaja siempre con un caso aplicado.

El curso tiene **3 sesiones de 2 horas**:

| Sesión | Tema | Presentación | Notebook |
|:--|:--|:--|:--|
| 1 | Introducción a los SEM y análisis de senderos | [Ver presentación](https://etarazonav.github.io/sem-ulima/presentaciones/sesion1.html) | [`S1_path_analysis.ipynb`](notebooks/S1_path_analysis.ipynb) |
| 2 | El componente de medida del SEM: análisis factorial confirmatorio (AFC) | [Ver presentación](https://etarazonav.github.io/sem-ulima/presentaciones/sesion2.html) | [`S2_AFC.ipynb`](notebooks/S2_AFC.ipynb) |
| 3 | Modelo estructural completo y reporte de resultados | [Ver presentación](https://etarazonav.github.io/sem-ulima/presentaciones/sesion3.html) | [`S3_SEM.ipynb`](notebooks/S3_SEM.ipynb) |

### Material de consulta para todas las sesiones

**[Guía de índices de ajuste en SEM (PDF)](https://etarazonav.github.io/sem-ulima/recursos/guia_indices_ajuste.pdf)**: qué índices son mejores cuanto más altos y cuáles cuanto más bajos, cómo se calcula cada uno, qué umbrales se recomiendan (con su fuente) y cómo tomar la decisión.

## Cómo usar los notebooks

No necesitas instalar nada: los notebooks se ejecutan en Google Colab con R.

1. Abre el notebook de la sesión:

   **Sesión 1:** [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/etarazonav/sem-ulima/blob/main/notebooks/S1_path_analysis.ipynb)

   **Sesión 2:** [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/etarazonav/sem-ulima/blob/main/notebooks/S2_AFC.ipynb)

   **Sesión 3:** [![Abrir en Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/etarazonav/sem-ulima/blob/main/notebooks/S3_SEM.ipynb)

2. Ve a **Archivo → Guardar una copia en Drive**, para que tus cambios queden en tu cuenta.
3. Revisa que el entorno sea R: **Entorno de ejecución → Cambiar tipo de entorno de ejecución → R**.
4. Ejecuta la primera celda al inicio de la clase. Instala los paquetes en 1 a 2 minutos.

Los datos se cargan solos desde este repositorio, así que no hace falta descargarlos.

## El caso: encuesta de lealtad

[`datos/lealtad_telecom.csv`](datos/lealtad_telecom.csv) es una encuesta **sintética** (simulada) a 500 clientes de una empresa de telecomunicaciones. Todos los ítems se responden en una escala de 1 a 10.

| Bloque | Variables |
|:--|:--|
| Experiencia con el producto | `P07.1` a `P07.4` |
| Momentos de verdad | `P08.1` a `P08.7` |
| Mente del consumidor | `P09.1` a `P09.7` |
| Resultado del enfoque | `P10.1` a `P10.6` |
| Ítems únicos | `Imagen`, `Satisfaccion`, `Confianza`, `Recomendacion` |

La sesión 1 usa los ítems únicos. La sesión 2 usa los cuatro bloques de ítems (24 ítems) para el análisis factorial confirmatorio, y la sesión 3 los usa en el modelo estructural completo. El ejemplo de segundo orden de la sesión 2 (Brown, 2015) viene incluido en el notebook como matriz de correlaciones, así que no necesita otra base de datos.

Los datos son simulados con fines didácticos: no corresponden a ninguna empresa ni a personas reales.

## Contenido del repositorio

```
sem-ulima/
├── README.md
├── presentaciones/  presentaciones de cada sesión (HTML)
├── notebooks/   notebooks de R para Google Colab, uno por sesión
├── recursos/    material de consulta para todas las sesiones (guía de índices de ajuste)
└── datos/       base de datos del caso
```

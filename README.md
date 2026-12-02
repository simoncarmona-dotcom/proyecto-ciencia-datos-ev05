# Proyecto Final de Ciencia de Datos: Balance de Campeones, Dificultad Mecánica y Escalado Temporal en *League of Legends* (`v1.0.0`)

* **Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (`228118`) – Ficha `3223873`
* **Competencia:** `220501094` – Estructurar propuesta técnica de servicio de tecnología de la información según requisitos técnicos y normativa
* **Resultado de Aprendizaje:** `220501094-01` – Definir especificaciones técnicas del software de acuerdo con las características del software a construir
* **Evidencia Final:** `GA1-220501094-01-AA1-EV09` – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial *(integra EV02, EV03, EV05, EV06, EV07 y EV08)*
* **Aprendiz:** Simón Carmona Toro
* **Instructor:** Carlos Enrique Navia Torres
* **Repositorio GitHub:** [https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05](https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05)
* **Bitácora de Prompts (IA):** [`prompts.md`](prompts.md)
* **Informe Analítico Final:** [`reports/analytical_report.md`](reports/analytical_report.md) | [`reports/analytical_report.pdf`](reports/analytical_report.pdf)

---

## 1. Descripción del Proyecto y Pregunta Analítica

Este repositorio consolida el ciclo completo de ciencia de datos aplicado al ecosistema competitivo de ***League of Legends***: desde la formulación de la pregunta de negocio (EV02), la validación de fuentes abiertas (EV03), el diagnóstico de calidad (EV05), la limpieza y estructuración en Pandas (EV07) hasta el análisis descriptivo, bivariado, visual y ejecutivo apoyado críticamente en inteligencia artificial (**EV09**).

### Pregunta Analítica Principal
> *«¿De qué manera la clase de rol de un campeón (Asesino, Mago, Tirador, Tanque, Luchador o Soporte), su índice de dificultad mecánica y la duración total del encuentro influyen en la variación de su tasa de victoria (Win Rate), tasa de selección (Pick Rate) y tasa de bloqueo (Ban Rate) en el metajuego clasificatorio de League of Legends?»*

---

## 2. Resumen de Resultados Clave

El análisis sobre **96 asignaciones campeón-rol únicas** (70 campeones) y **497 partidas clasificatorias válidas** (depuradas de 3 partidas *remake* $< 5$ min y con 0 valores nulos) arrojó cuatro conclusiones principales:

1. **Especialización por Clase y Rol:** Los **Tiradores (`Marksman`)** lideran la tasa de victoria global (**51.54%**, alcanzando **52.14%** en `ADC` y **53.19%** en `MID`). Los **Luchadores (`Fighter`)** son la clase más versátil (superan el **50%** en los 5 carriles), mientras que los **Asesinos (`Assassin`)** sufren la mayor presión de bloqueo (**22.82% Ban Rate**) y caen a **47.88%** fuera de sus roles naturales.
2. **Paradoja de la Dificultad Mecánica:** Los campeones de **Baja Dificultad (1–3)** promedian mayor tasa de victoria (**51.18%**, mediana **51.48%**) y menor bloqueo (**16.02%**) que los de **Alta Dificultad (7–10)** (**50.33%** de victoria y **20.64%** de bloqueo; Spearman $\rho = -0.017, p = 0.873$; Kruskal-Wallis $H = 1.67, p = 0.434$).
3. **Escalado Temporal y Motor Económico:** El **85.31%** de las partidas supera los 25 minutos (media **32.40 min**, mediana **32.32 min**). El oro ganado explica el **77.6%** de la variabilidad del daño total infligido ($r = +0.881, p < 0.001$) y crece con la duración ($r = +0.665$). En partidas largas ($> 35$ min), **Magos (`75.00%`)**, **Tiradores (`62.96%`)** y **Tanques (`61.11%`)** lideran las victorias.
4. **Valores Atípicos en KDA:** Se detectaron **58 partidas atípicas** en `kda_partida` ($> 14.50$, el **94.8%** con 0 o 1 muerte) que inflan la media en +56.2% (de **3.90** a **6.09**), demostrando la necesidad de reportar la **mediana (`3.25`)**.

### Visualizaciones Destacadas

![Mapa de Calor: Tasa de Victoria por Clase y Rol](reports/figures/winrate_by_class_and_role_heatmap.png)

![Relación entre Oro Ganado y Daño Total Infligido](reports/figures/gold_vs_damage_scatter.png)

*(Las 6 visualizaciones completas se encuentran en [`reports/figures/`](reports/figures/) y detalladas en [`reports/analytical_report.md`](reports/analytical_report.md) y [`reports/analytical_report.pdf`](reports/analytical_report.pdf)).*

---

## 3. Uso Documentado de Inteligencia Artificial

El proyecto documenta de forma transparente el uso de asistentes de IA (Google Gemini y OpenAI ChatGPT) en la bitácora **[`prompts.md`](prompts.md)**, registrando:
- Los **11 apartados obligatorios** del desarrollo (planteamiento, diccionario de datos, carga, análisis univariado, análisis bivariado, visualización, hallazgos, informe, versionamiento, sustentación y depuración).
- **9 técnicas distintas de ingeniería de prompts** (rol, contexto estructurado, formato de salida, restricciones, *few-shot*, paso a paso, encadenamiento, refinamiento iterativo y autoverificación).
- Los errores e imprecisiones de la IA detectados y corregidos (incluyendo la depuración de barras categóricas en Seaborn 0.13), la reflexión final crítica y la declaración de uso responsable.

---

## 4. Estructura del Repositorio

```text
proyecto-ciencia-datos/
├── README.md                                   # Descripción, resultados, estructura e instrucciones
├── prompts.md                                  # Bitácora completa de prompts e ingeniería de prompts (EV09)
├── .gitignore                                  # Exclusiones de Git
├── requirements.txt                            # Dependencias completas de Python
├── data/
│   ├── raw/                                    # Datasets originales sin modificar (Kaggle / Riot Data Dragon)
│   └── processed/                              # Datasets limpios y consolidados (CSV y Parquet - EV07)
├── notebooks/
│   ├── data_quality.ipynb                      # Diagnóstico de calidad inicial (EV05)
│   ├── pandas_labs.ipynb                       # Laboratorios guiados y 21 retos Instacart (EV06)
│   ├── data_preparation.ipynb                  # Limpieza, indicadores y tabla maestra LoL (EV07)
│   └── analytical_report.ipynb                 # Análisis descriptivo, bivariado, pruebas y figuras (EV09)
└── reports/
    ├── data_quality.md                         # Informe de diagnóstico inicial (EV05)
    ├── data_preparation_report.md              # Informe de preparación y limpieza (EV07)
    ├── analytical_report.md                    # Informe analítico final en 10 apartados APA 7.ª (EV09)
    ├── analytical_report.pdf                   # Versión PDF del informe analítico final (EV09)
    └── figures/                                # 6 visualizaciones exportadas a 300 DPI (EV09)
        ├── champion_class_distribution.png
        ├── match_duration_distribution.png
        ├── winrate_by_class_and_role_heatmap.png
        ├── winrate_by_difficulty_boxplot.png
        ├── scaling_winrate_by_duration_lines.png
        └── gold_vs_damage_scatter.png
```

---

## 5. Instrucciones para Reproducir el Análisis

### Prerrequisitos
- Python 3.10 o superior y `pip`.

### Pasos de Ejecución
1. **Clonar el repositorio en su versión final (`v1.0.0` / `main`):**
   ```bash
   git clone https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05.git
   cd proyecto-ciencia-datos-ev05
   git checkout v1.0.0
   ```
2. **Crear entorno virtual e instalar las dependencias:**
   ```bash
   python -m venv .venv
   # En Windows (PowerShell):
   .venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
3. **Ejecutar el cuaderno principal del proyecto final:**
   ```bash
   jupyter notebook notebooks/analytical_report.ipynb
   ```
   Ejecutar **Kernel → Restart & Run All** para reproducir de principio a fin las tablas estadísticas, pruebas de hipótesis y las 6 visualizaciones exportadas en `reports/figures/`.

# Bitácora de Prompts e Ingeniería de Prompts (EV09)

## Ficha del Proyecto

| Campo | Información |
| :--- | :--- |
| **Programa de Formación** | Tecnólogo en Análisis y Desarrollo de Software (`228118`) |
| **Ficha** | `3223873` |
| **Evidencia de Aprendizaje** | `GA1-220501094-01-AA1-EV09` – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial |
| **Nombre del Proyecto** | Balance de Campeones, Tasas de Selección/Bloqueo (*Pick/Ban Rate*), Dificultad Mecánica y Escalado Temporal en *League of Legends* |
| **Aprendiz** | Simón Carmona Toro |
| **Instructor** | Carlos Enrique Navia Torres |
| **Repositorio GitHub** | [https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05](https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05) |
| **Asistentes de IA Utilizados** | Google Gemini (Gemini 2.5 Pro) y OpenAI ChatGPT (GPT-4o) |
| **Fecha de Inicio / Cierre** | Diciembre de 2026 |

---

## Catálogo de Técnicas de Prompting Aplicadas

1. **Asignación de rol:** Asignar una especialidad técnica al asistente (ej. analista de datos senior en Python/Pandas o revisor de estilo APA 7.ª).
2. **Contexto estructurado:** Entregar el esquema real de columnas, tipos de dato, tamaño muestral y pregunta analítica del proyecto sin exponer datos sensibles.
3. **Formato de salida:** Definir con precisión la estructura esperada (tabla Markdown con columnas exactas, código ejecutable modular, apartados numerados).
4. **Restricciones:** Imponer límites estrictos (no inventar cifras, usar solo librerías del `requirements.txt`, rutas relativas, paletas accesibles).
5. **Few-shot:** Entregar uno o dos ejemplos modelo del estilo de redacción, clasificación o interpretación esperada antes de solicitar el resto.
6. **Paso a paso:** Pedir al modelo descomponer la lógica analítica o estadística en pasos verificables antes de generar el resultado final.
7. **Encadenamiento de prompts:** Utilizar la salida verificada de un paso previo como entrada directa del siguiente prompt.
8. **Refinamiento iterativo:** Mejorar un prompt inicial (borrador o *zero-shot*) corrigiendo ambigüedades, omisiones técnicas o defectos visuales.
9. **Autoverificación:** Solicitar a la IA revisar su propia propuesta frente a una lista de chequeo de consistencia de código, cifras y normas APA.

---

## Apartado 1. Planteamiento (Momento 2)

### Prompt 1.1 – Desglose de la pregunta analítica en subpreguntas medibles
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Asignación de rol, Contexto estructurado, Formato de salida, Restricciones.
* **Objetivo del prompt:** Dividir la pregunta analítica formulada en EV02 en 4 subpreguntas operativas que puedan responderse directamente con las columnas disponibles en los datasets limpios de League of Legends.
* **Prompt completo y literal:**
  > Actúa como un analista de datos senior especializado en analítica de videojuegos. Tengo un proyecto individual sobre balance de campeones en *League of Legends* con la pregunta analítica: «¿De qué manera la clase de rol de un campeón, su índice de dificultad mecánica y la duración total del encuentro influyen en la variación de su tasa de victoria (Win Rate), tasa de selección (Pick Rate) y tasa de bloqueo (Ban Rate)?». Mis datasets procesados contienen: `df_champ` (96 registros campeón-rol con `champion_class`, `role`, `tier`, `win_rate`, `pick_rate`, `ban_rate`, `kda`, `difficulty`) y `df_master` (497 partidas válidas con `win`, `duration_min`, `rango_duracion`, `gold_earned`, `damage_dealt`, `dano_por_minuto`, `kda_partida`). Divide la pregunta principal en exactamente 4 subpreguntas numeradas (SP1 a SP4) en formato de lista Markdown, indicando qué columnas responden cada una. Restricción: no incluyas variables que no existan en el esquema (como ELO o dragones).
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Momento 2, Sección 2.2) y [`reports/analytical_report.md`](reports/analytical_report.md) (Sección 3.2).
* **Verificación y ajustes hechos por el aprendiz:** Se validó que cada subpregunta correspondiera exactamente con columnas existentes en `lol_champions_consolidated.parquet` y `lol_master_analytics.parquet`. Se ajustó la SP4 para incluir explícitamente el análisis de valores atípicos en `kda_partida`, conectando con el requisito del Momento 5 de la guía.

---

## Apartado 2. Diccionario de Datos (Momento 2)

### Prompt 2.1 – Estructuración del diccionario de datos con clasificación estadística (EV08)
* **Herramienta y modelo:** OpenAI ChatGPT (GPT-4o)
* **Técnicas de prompting aplicadas:** Contexto estructurado, Few-shot, Formato de salida, Restricciones.
* **Objetivo del prompt:** Generar la tabla completa del diccionario de datos alineada con los tipos reales de Pandas y la taxonomía estadística de la EV08.
* **Prompt completo y literal:**
  > A partir de los esquemas de `lol_champions_consolidated.parquet` y `lol_master_analytics.parquet` (columnas: `champion_name`, `champion_class`, `role`, `tier`, `meta_score`, `win_rate`, `pick_rate`, `ban_rate`, `kda`, `difficulty`, `rango_dificultad`, `match_id`, `win`, `kills`, `deaths`, `assists`, `damage_dealt`, `gold_earned`, `duration_min`, `rango_duracion`, `dano_por_minuto`, `oro_por_minuto`, `kda_partida`, `patch`), construye un diccionario de datos en tabla Markdown con exactamente estas 5 columnas: `Variable | Descripción | Tipo de dato en Pandas | Tipo de variable estadística | Unidad`.
  > Sigue estos dos ejemplos de estilo (*few-shot*):
  > - `| tier | Clasificación jerárquica de fuerza en el metajuego (S+ > S > A > B > C > D) | category (ordenada) | Cualitativa ordinal | Nivel jerárquico |`
  > - `| duration_min | Duración total del encuentro clasificatorio en minutos | float32 | Cuantitativa continua | Minutos (min) |`
  > Restricción: distingue correctamente que `match_id` es cualitativa nominal (identificador) y `win` es cualitativa nominal binaria, aunque en Pandas sean enteros.
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Momento 2, Sección 2.4) y commit `6e1d57c`.
* **Verificación y ajustes hechos por el aprendiz:** Se contrastaron los 22 tipos de dato en Pandas contra la salida real de `df_champ.info()` y `df_master.info()`. Se corrigió `meta_score` y `kda` a `float32` (la IA había sugerido `float64` por defecto) para reflejar el *downcasting* real realizado en la EV07.

---

## Apartado 3. Carga y Validación (Momento 3)

### Prompt 3.1 – Contraste *Zero-shot* vs. Prompt refinado para carga y validación reproducible
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Refinamiento iterativo, Contexto estructurado, Restricciones, Formato de salida.
* **Objetivo del prompt:** Practicar la mejora desde un prompt *zero-shot* vago hasta un prompt estructurado que produzca código de carga reproducible con rutas relativas y validaciones `assert`.
* **Prompt completo y literal:**
  > **Versión inicial (*zero-shot*):** «Dame código en Python para cargar mis archivos parquet de League of Legends y revisar que estén bien.»
  >
  > **Versión refinada:** «Actúa como ingeniero de datos en Python. Escribe dos celdas de Jupyter Notebook (`notebooks/analytical_report.ipynb`) que carguen `lol_champions_consolidated.parquet` y `lol_master_analytics.parquet` usando `pathlib.Path` con rutas relativas (`../data/processed`, con respaldo a `data/processed` si se ejecuta desde la raíz). Importa únicamente `pandas`, `numpy`, `matplotlib.pyplot`, `seaborn` y `scipy.stats`. Crea `rango_dificultad` con `pd.cut` (1-3 Baja, 4-6 Media, 7-10 Alta) y columnas `_pct` multiplicadas por 100. En la segunda celda valida `.info()`, `.shape`, cero nulos con `assert` y confirma que `duration_sec >= 300`. Restricción: no uses rutas absolutas de Windows.»
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Momento 3, Celdas de código 1 y 2) y commit `6e1d57c`.
* **Verificación y ajustes hechos por el aprendiz:** La versión *zero-shot* generaba rutas absolutas genéricas (`'datos.parquet'`) y omitía `assert`. Con el prompt refinado, el código se ejecutó desde `notebooks/` confirmando `(96, 35)` en `df_champ`, `(497, 40)` en `df_master` y 0 valores nulos.

---

## Apartado 4. Análisis Univariado (Momento 4)

### Prompt 4.1 – Función reutilizable de medidas descriptivas y frecuencias
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Asignación de rol, Paso a paso, Formato de salida, Restricciones.
* **Objetivo del prompt:** Calcular sistemáticamente tendencia central (media, mediana), dispersión (DE, rango, Q1, Q3, IQR) y frecuencias absolutas y relativas sin omitir métricas exigidas en la guía.
* **Prompt completo y literal:**
  > Como analista estadístico en Python/Pandas, genera paso a paso dos funciones limpias y reutilizables: (1) `resumen_cuantitativo(df, columnas)` que parta de `describe().T` y agregue columnas `range` (`max - min`) e `iqr` (`75% - 25%`), renombrando `50%` a `median`, redondeado a 2 decimales; y (2) `tabla_frecuencias(df, col)` que combine `value_counts()` y `value_counts(normalize=True) * 100`. Aplícalas a las columnas cuantitativas y cualitativas de `df_champ` y `df_master`. Restricción: devuelve solo código Python ejecutable sin texto adicional.
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Momento 4, Celdas de código 3 y 4) y commit `b9887e2`.
* **Verificación y ajustes hechos por el aprendiz:** Se ejecutaron ambas funciones y se verificaron manualmente la media (`50.59%`) y desviación estándar (`2.21%`) de `win_rate_pct`, así como la discrepancia entre media (`6.09`) y mediana (`3.25`) en `kda_partida`, que motivó profundizar el análisis de atípicos en el Momento 5.

---

## Apartado 5. Análisis Bivariado (Momento 5)

### Prompt 5.1 – Cruces por segmentos, correlaciones y contraste estadístico
* **Herramienta y modelo:** OpenAI ChatGPT (GPT-4o)
* **Técnicas de prompting aplicadas:** Encadenamiento de prompts, Paso a paso, Contexto estructurado, Restricciones.
* **Objetivo del prompt:** Construir las tablas `groupby`/`pivot_table`, calcular correlaciones de Pearson y Spearman, aplicar la prueba no paramétrica de Kruskal-Wallis y detectar valores atípicos mediante `1.5 × IQR`.
* **Prompt completo y literal:**
  > Usando las salidas verificadas del análisis univariado anterior (donde `df_champ` tiene 96 filas y `df_master` 497 partidas con `kda_partida` sesgado), diseña paso a paso el código en Pandas y `scipy.stats` para:
  > 1. Agrupar `df_champ` por `champion_class` y generar una `pivot_table` de `win_rate_pct` (`champion_class` × `role`).
  > 2. Agrupar `df_champ` por `rango_dificultad` y calcular Spearman (`difficulty` vs `win_rate_pct` y `ban_rate_pct`) más Kruskal-Wallis de `win_rate_pct` entre los 3 rangos.
  > 3. Calcular matriz de correlación de Pearson en `df_master` y detectar valores atípicos con el criterio `1.5 * IQR` en todas las variables numéricas clave, comparando la media de `kda_partida` con y sin atípicos.
  > Restricción: usa `observed=True` en todos los `groupby` sobre variables `category` para evitar `FutureWarning` en Pandas 3.x.
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Momento 5, Celdas de código 7, 8, 10 y 11) y commit `f80c00a`.
* **Verificación y ajustes hechos por el aprendiz:** Se contrastaron todas las salidas ejecutadas: $r = +0.8806$ ($p = 1.07 \times 10^{-162}$) entre `gold_earned` y `damage_dealt`, Kruskal-Wallis $H = 1.6702$ ($p = 0.4338$) para dificultad, y exactamente **58 atípicos** en `kda_partida` ($> 14.50$), reduciendo la media de `6.09` a `3.90` al excluirlos.

---

## Apartado 6. Visualización (Momentos 4 y 5)

### Prompt 6.1 – Diseño y exportación de las 6 figuras en `reports/figures/`
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Asignación de rol, Contexto estructurado, Formato de salida, Restricciones.
* **Objetivo del prompt:** Generar 6 visualizaciones de 5 tipos distintos acordes con la tabla de correspondencia de la EV08, con títulos numerados, ejes etiquetados con unidades y exportación a 300 DPI.
* **Prompt completo y literal:**
  > Actúa como especialista en visualización científica con Matplotlib y Seaborn. Crea el código para 6 figuras exportadas con `plt.savefig(..., dpi=300, bbox_inches='tight')` en `RUTA_FIGURES` con nombres en inglés:
  > 1. `champion_class_distribution.png`: barras horizontales ordenadas por frecuencia con etiqueta `N (%)`.
  > 2. `match_duration_distribution.png`: histograma + KDE con líneas verticales de media, mediana y umbrales 25 y 35 min.
  > 3. `winrate_by_class_and_role_heatmap.png`: mapa de calor `RdBu` centrado en `50.0%` con anotaciones de 2 decimales.
  > 4. `winrate_by_difficulty_boxplot.png`: panel doble (1×2) de boxplot + stripplot para `win_rate_pct` y `ban_rate_pct`.
  > 5. `scaling_winrate_by_duration_lines.png`: panel doble (1×2) de gráfico de líneas de `win_rate_pct` y `dpm_medio` por `rango_duracion`.
  > 6. `gold_vs_damage_scatter.png`: diagrama de dispersión con `hue='rango_duracion'`, línea de regresión y cuadro de texto con `r`, `R²` y `p`.
  > Restricción: cada figura debe incluir título numerado en español, etiquetas de ejes con unidad y sin superposición de texto.
* **Enlace a la evidencia:** [`reports/figures/`](reports/figures/) (6 archivos PNG) y commit `ded20cf`.
* **Verificación y ajustes hechos por el aprendiz:** Al abrir e inspeccionar visualmente los 6 PNG generados, se detectaron tres defectos en la primera versión (barras desalineadas en Figura 1, desplazamiento horizontal en cajas de Figura 4 y ausencia del recuadro estadístico en Figura 6), los cuales se depuraron en el Apartado 11 hasta lograr gráficos limpios y verificados.

---

## Apartado 7. Hallazgos (Momento 6)

### Prompt 7.1 – Síntesis de hallazgos y recomendaciones estrictamente anclados a cifras reales
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Encadenamiento de prompts, Restricciones, Formato de salida, Autoverificación.
* **Objetivo del prompt:** Redactar la respuesta a la pregunta analítica, 4 hallazgos clave y 4 recomendaciones accionables utilizando únicamente las cifras obtenidas en las celdas 3 a 11 del notebook.
* **Prompt completo y literal:**
  > Con base EXCLUSIVA en estas salidas reales de mi notebook (no inventes ni redondees de otra forma ninguna cifra):
  > - Clases: Marksman 51.54% WR (ADC 52.14%, MID 53.19%), Fighter >50.08% en los 5 roles, Assassin 22.82% Ban Rate (51.26% Jungle, 47.88% ADC), Tank 11.90% Pick Rate.
  > - Dificultad: Baja 51.18% WR (mediana 51.48%, Ban 16.02%), Media 50.57% (Ban 20.82%), Alta 50.33% (Ban 20.64%); Spearman WR rho=-0.0165 (p=0.8733), Kruskal-Wallis H=1.6702 (p=0.4338).
  > - Duración (n=497): media 32.40 min, mediana 32.32 min, 85.31% > 25 min; en >35 min: Mage 75.00%, Marksman 62.96%, Tank 61.11%.
  > - Correlaciones y atípicos: Oro vs Daño r=0.8806 (R²=77.6%, p=1.07e-162); Duración vs Oro r=0.6652; 58 atípicos en kda_partida (>14.50, 55 con 0-1 muertes) inflan media de 3.90 a 6.09 vs mediana 3.25.
  > Redacta: (a) 1 párrafo respondiendo la pregunta principal, (b) 4 hallazgos con estructura Qué se encontró / Evidencia / Implicación, y (c) 4 recomendaciones accionables. Al final haz una autoverificación confirmando que ninguna cifra fue inventada.
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Momento 6) y [`reports/analytical_report.md`](reports/analytical_report.md) (Secciones 7 y 8).
* **Verificación y ajustes hechos por el aprendiz:** Se comprobó dígito por dígito que cada porcentaje, correlación y valor $p$ coincidiera con las salidas del notebook. Se ajustó la precisión de $R^2$ de `77.5%` a `77.6%` para mantener uniformidad exacta con el recuadro de la Figura 6.

---

## Apartado 8. Informe Analítico (Momento 7)

### Prompt 8.1 – Estructuración del informe ejecutivo en 10 apartados y referencias APA 7.ª
* **Herramienta y modelo:** OpenAI ChatGPT (GPT-4o)
* **Técnicas de prompting aplicadas:** Asignación de rol, Formato de salida, Restricciones, Autoverificación.
* **Objetivo del prompt:** Organizar el informe final en `reports/analytical_report.md` cumpliendo rigurosamente los 10 apartados exigidos en las páginas 38–39 de la guía y la citación APA 7.ª de literatura, datasets y asistentes de IA.
* **Prompt completo y literal:**
  > Actúa como editor académico especializado en normas APA 7.ª edición para informes de ciencia de datos. Organiza los resultados y figuras verificadas en `reports/analytical_report.md` con exactamente los 10 apartados obligatorios: 1. Portada, 2. Resumen ejecutivo (máximo media página), 3. Contexto y pregunta analítica, 4. Datos (fuentes, diccionario, resumen de limpieza EV05-EV07), 5. Metodología (herramientas + uso de IA), 6. Resultados (univariado y bivariado con las 6 figuras enlazadas e interpretadas), 7. Respuesta y hallazgos, 8. Recomendaciones, 9. Limitaciones y próximos pasos, 10. Referencias en APA 7.ª (incluyendo citación de Google Gemini y OpenAI ChatGPT). Restricción: solo cita fuentes reales y verificables usadas en el proyecto; verifica al final que el Resumen Ejecutivo no supere media página al exportar a PDF.
* **Enlace a la evidencia:** [`reports/analytical_report.md`](reports/analytical_report.md), [`reports/analytical_report.pdf`](reports/analytical_report.pdf) y commit `4bc2be5`.
* **Verificación y ajustes hechos por el aprendiz:** Al exportar a PDF mediante Edge en modo *headless*, se verificó con `PyPDF2` que no existieran fugas de sintaxis LaTeX sin renderizar y se ajustó la altura de la portada CSS (`22.2 cm`) para evitar que la fecha saltara a una segunda página en blanco.

---

## Apartado 9. Versionamiento y Documentación (Momento 8)

### Prompt 9.1 – Flujo Git-Flow, etiqueta `v1.0.0` y actualización de `README.md`
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Contexto estructurado, Formato de salida, Restricciones.
* **Objetivo del prompt:** Definir el flujo exacto de commits atómicos en `feature/analytical-report`, su fusión ordenada hacia `develop` y `main`, el etiquetado `v1.0.0` y la estructura final del `README.md`.
* **Prompt completo y literal:**
  > Tengo el repositorio `proyecto-ciencia-datos` en Windows (PowerShell) con las ramas `main` y `develop` sincronizadas desde la EV07. Requiero: (1) una lista secuencial de comandos Git para trabajar en `feature/analytical-report` registrando los 8 mensajes de commit exactos de la guía EV09, fusionar a `develop`, luego a `main` y crear/publicar el tag `v1.0.0`; y (2) la estructura Markdown del `README.md` final con descripción, pregunta analítica, resumen de resultados integrando 2 figuras (`winrate_by_class_and_role_heatmap.png` y `gold_vs_damage_scatter.png`), árbol del repositorio, instrucciones de reproducción y enlace directo a `prompts.md`. Restricción: no sobrescribas ni borres archivos ni ramas de evidencias anteriores (`ev05`, `ev06`, `ev07`).
* **Enlace a la evidencia:** [`README.md`](README.md), historial de commits de la rama `feature/analytical-report` y etiqueta `v1.0.0`.
* **Verificación y ajustes hechos por el aprendiz:** Se ejecutó cada commit verificando `git status` y `git log --oneline`, confirmando que los 8 mensajes de commit y el tag `v1.0.0` quedaran registrados y publicados en GitHub.

---

## Apartado 10. Sustentación (Momento 9)

### Prompt 10.1 – Guion de sustentación de 8 a 10 minutos y banco de preguntas técnicas
* **Herramienta y modelo:** OpenAI ChatGPT (GPT-4o)
* **Técnicas de prompting aplicadas:** Asignación de rol, Paso a paso, Formato de salida, Restricciones.
* **Objetivo del prompt:** Preparar una estructura de exposición oral de 8 a 10 minutos recorriendo el informe analítico, seleccionar el caso real de refinamiento de prompt a demostrar y practicar preguntas técnicas sobre código y cifras.
* **Prompt completo y literal:**
  > Actúa como instructor evaluador de ciencia de datos del SENA. Con base en mi informe `reports/analytical_report.pdf` y mi bitácora `prompts.md`, diseña paso a paso: (1) un guion cronometrado de 9 minutos (dividido en: problema y pregunta 1.5 min, datos y limpieza 1.5 min, 3 visualizaciones clave —Figuras 3, 4 y 6— 3 min, respuesta/recomendaciones/limitaciones 1.5 min, y demostración de mi bitácora mostrando el refinamiento de la Figura 1 en 1.5 min); y (2) 5 preguntas críticas de defensa técnica sobre el código en Pandas/Seaborn y la interpretación estadística (como el impacto de los 58 atípicos en KDA y por qué se usó Kruskal-Wallis). Restricción: mantén las respuestas concisas y defendibles verbalmente.
* **Enlace a la evidencia:** Guion verificado contra [`reports/analytical_report.pdf`](reports/analytical_report.pdf) y ejemplo de depuración en Apartado 11 de [`prompts.md`](prompts.md).
* **Verificación y ajustes hechos por el aprendiz:** Se ensayó la explicación de cada línea de código del notebook (`pd.cut`, `pivot_table`, `stats.kruskal`, `1.5 * IQR` y `dodge=False` en Seaborn) para asegurar dominio total durante la sustentación presencial.

---

## Apartado 11. Depuración (Resolución de Errores Reales)

### Prompt 11.1 – Corrección de barras desalineadas en Seaborn 0.13 (Figura 1 y Figura 4)
* **Herramienta y modelo:** Google Gemini (Gemini 2.5 Pro)
* **Técnicas de prompting aplicadas:** Refinamiento iterativo, Contexto estructurado, Paso a paso, Autoverificación.
* **Objetivo del prompt:** Resolver un error visual real detectado al inspeccionar `champion_class_distribution.png` y `winrate_by_difficulty_boxplot.png` en Seaborn 0.13.2 con columnas de tipo `category`.
* **Prompt completo y literal:**
  > Al ejecutar `sns.barplot(data=conteo_clases, y='champion_class', x='cantidad', hue='champion_class', palette=palette, legend=False)` sobre una columna `category`, las barras aparecieron delgadas, desplazadas verticalmente y ordenadas alfabéticamente (`Assassin` arriba), mientras mis etiquetas de texto `ax.text(...)` quedaron ordenadas por frecuencia (`27 (28.1%)` apareció al lado de `Assassin` en vez de `Fighter`). Algo similar ocurrió con `sns.boxplot(..., hue='rango_dificultad')` donde las cajas quedaron corridas respecto a los puntos de `stripplot`. Explícame paso a paso por qué ocurre esto en Seaborn 0.13 y entrega el código corregido con una autoverificación de que el orden de barras y etiquetas coincida al 100%.
* **Enlace a la evidencia:** [`notebooks/analytical_report.ipynb`](notebooks/analytical_report.ipynb) (Celdas de código 5 y 8) y figuras corregidas [`reports/figures/champion_class_distribution.png`](reports/figures/champion_class_distribution.png) y [`reports/figures/winrate_by_difficulty_boxplot.png`](reports/figures/winrate_by_difficulty_boxplot.png).
* **Verificación y ajustes hechos por el aprendiz:** Se convirtió `conteo_clases['champion_class']` a `str`, se pasaron explícitamente `order=orden_clases`, `hue_order=orden_clases` y `dodge=False` tanto en `barplot` como en `boxplot`. Tras re-ejecutar el notebook, se abrieron las imágenes PNG para confirmar visualmente la alineación exacta entre cada barra/caja y su etiqueta numérica.

---

## Sección 12. Cierre de la Bitácora

### 12.1. Matriz de Técnicas de Prompting Usadas por Apartado

*(Total de técnicas distintas aplicadas: **9 técnicas**, superando el mínimo obligatorio de 6).*

| Apartado | Rol | Contexto estructurado | Formato de salida | Restricciones | Few-shot | Paso a paso | Encadenamiento | Refinamiento iterativo | Autoverificación |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Planteamiento** | X | X | X | X | | | | | |
| **2. Diccionario de datos** | | X | X | X | X | | | | |
| **3. Carga y validación** | | X | X | X | | | | X | |
| **4. Análisis univariado** | X | | X | X | | X | | | |
| **5. Análisis bivariado** | | X | | X | | X | X | | |
| **6. Visualización** | X | X | X | X | | | | | |
| **7. Hallazgos** | | | X | X | | | X | | X |
| **8. Informe analítico** | X | | X | X | | | | | X |
| **9. Versionamiento y docs** | | X | X | X | | | | | |
| **10. Sustentación** | X | | X | X | | X | | | |
| **11. Depuración** | | X | | | | X | | X | X |
| **Total apartados por técnica** | **5** | **7** | **8** | **10** | **1** | **4** | **2** | **2** | **3** |

### 12.2. Errores e Imprecisiones de la IA Detectados y Corregidos

1. **Error de ordenamiento y desplazamiento visual en Seaborn 0.13 (`hue` sobre columnas `category`):** En la primera versión de la Figura 1 (`champion_class_distribution.png`), el código sugerido por la IA usó `hue='champion_class'` sin `dodge=False` ni `order=`, provocando que las barras se ordenaran alfabéticamente y las etiquetas de texto quedaran asignadas a clases incorrectas (`27 (28.1%)` junto a `Assassin`). Se detectó mediante inspección visual directa del PNG y se corrigió agregando `astype(str)`, `order=orden_clases`, `hue_order=orden_clases` y `dodge=False`.
2. **Desalineación entre `boxplot` y `stripplot` en la Figura 4:** La IA omitió `dodge=False` al asignar `hue='rango_dificultad'` en `sns.boxplot`, desplazando las cajas lateralmente respecto a los puntos del `stripplot`. Se corrigió añadiendo `dodge=False`.
3. **Tipos de datos asumidos por defecto en el diccionario de datos:** La IA propuso inicialmente `float64` para `meta_score`, `win_rate` y `kda`, omitiendo la optimización a `float32` aplicada en la EV07. Se verificó contra `df_champ.info()` y se corrigió cada tipo real.
4. **Discrepancia de cifras estimadas vs. salidas reales de `scipy.stats`:** Antes de contrastar con la ejecución del notebook, un borrador preliminar redondeó la mediana de Baja Dificultad y el estadístico de Kruskal-Wallis. Se ejecutó `scipy.stats.kruskal` y `scipy.stats.spearmanr` sobre los datos reales y se actualizaron los valores exactos ($H = 1.6702, p = 0.4338$; mediana `51.48%`; $R^2 = 77.6\%$) en el notebook y el informe.
5. **Desbordamiento de la portada al exportar el PDF:** El CSS inicial (`height: 90vh`) empujó la última línea de la portada a una segunda página. Se ajustó a `height: 22.2cm; box-sizing: border-box;` y se verificó con `PyPDF2` que el PDF resultante tuviera exactamente 14 páginas bien paginadas sin cortes indebidos.

### 12.3. Reflexión Final Crítica
El uso estructurado de asistentes de inteligencia artificial aceleró significativamente la escritura de funciones modulares en Pandas, la configuración estética de Matplotlib/Seaborn y la organización del informe en normas APA 7.ª edición. Sin embargo, el proyecto demostró empíricamente que **la calidad del resultado depende de dos competencias humanas irremplazables: la precisión al diseñar el prompt y la verificación rigurosa del resultado**.

Los prompts *zero-shot* genéricos produjeron código superficial o con supuestos incorrectos sobre rutas y tipos de datos; en cambio, combinar **contexto estructurado, restricciones explícitas y refinamiento iterativo** redujo errores y elevó la calidad técnica. Más importante aún, la auditoría manual de salidas numéricas y la inspección visual de cada gráfica fueron indispensables para detectar errores silenciosos (como barras mal etiquetadas en Seaborn) que ningún mensaje de excepción en Python había reportado. En consecuencia, la IA funciona como un multiplicador productivo cuando el analista mantiene el control metodológico, estadístico y crítico de todo el flujo de trabajo.

### 12.4. Declaración de Uso Responsable de la Inteligencia Artificial
Yo, **Simón Carmona Toro**, aprendiz del programa **Tecnólogo en Análisis y Desarrollo de Software (Ficha 3223873)** del **SENA – CTMA**, declaro que:
1. Los asistentes de inteligencia artificial (Google Gemini y OpenAI ChatGPT) fueron utilizados exclusivamente como herramientas de apoyo metodológico, de programación y de redacción técnica, y su uso quedó documentado con transparencia en los 11 apartados de esta bitácora y citado en normas APA 7.ª edición en el informe analítico.
2. No se compartieron datos personales, privados ni sujetos a restricciones legales con ningún asistente de IA; únicamente se suministraron esquemas de columnas, estadísticas agregadas y datasets abiertos públicos (Kaggle / Riot Data Dragon).
3. Todo el código en `notebooks/analytical_report.ipynb`, las seis figuras en `reports/figures/` y cada cifra reportada en `reports/analytical_report.md` y `.pdf` fueron ejecutados, contrastados y validados directamente en mi entorno local, asumiendo plena responsabilidad intelectual y técnica sobre las decisiones analíticas y conclusiones presentadas en la sustentación.

*Firma:* **Simón Carmona Toro**  
*Fecha:* Diciembre de 2026

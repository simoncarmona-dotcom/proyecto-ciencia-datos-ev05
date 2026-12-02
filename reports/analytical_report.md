# Informe Analítico Final: Balance de Campeones, Dificultad Mecánica y Escalado Temporal en *League of Legends*

---

## 1. Portada

* **Institución:** Servicio Nacional de Aprendizaje (SENA) – Centro de Tecnología de la Manufactura Avanzada (CTMA)
* **Programa de Formación:** Tecnólogo en Análisis y Desarrollo de Software (`228118`)
* **Ficha:** `3223873`
* **Competencia:** `220501094` – Estructurar propuesta técnica de servicio de tecnología de la información según requisitos técnicos y normativa
* **Resultado de Aprendizaje:** `220501094-01` – Definir especificaciones técnicas del software de acuerdo con las características del software a construir
* **Evidencia de Aprendizaje:** `GA1-220501094-01-AA1-EV09` – Proyecto final: informe analítico de la idea de proyecto de ciencia de datos con apoyo de inteligencia artificial
* **Nombre del Proyecto:** Ciencia de Datos Aplicada al Balance de Campeones, Tasas de Selección/Bloqueo (*Pick/Ban Rate*), Dificultad Mecánica y Escalado Estadístico por Clases en *League of Legends*
* **Aprendiz:** Simón Carmona Toro
* **Instructor:** Carlos Enrique Navia Torres
* **Fecha:** Diciembre de 2026
* **Repositorio GitHub:** [https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05](https://github.com/simoncarmona-dotcom/proyecto-ciencia-datos-ev05)

---

## 2. Resumen Ejecutivo

Este estudio cierra el ciclo de analítica de datos iniciado en la evidencia EV02, respondiendo mediante análisis estadístico descriptivo y visual en Python a la pregunta: *¿de qué manera la clase de rol de un campeón, su índice de dificultad mecánica y la duración total del encuentro influyen en la variación de su tasa de victoria (Win Rate), tasa de selección (Pick Rate) y tasa de bloqueo (Ban Rate) en el metajuego clasificatorio de League of Legends?*

A partir de tres fuentes abiertas validadas —consolidadas en **96 asignaciones campeón-rol únicas** (70 campeones) y **497 partidas clasificatorias válidas** tras eliminar duplicados y partidas canceladas (*remakes* $< 5$ min)—, la evidencia demuestra que: (1) la **clase y el carril** determinan la estabilidad competitiva, con los Tiradores liderando el rendimiento global (**51.54% de Win Rate**, **52.14%** en `ADC`), los Luchadores manteniendo un desempeño positivo en los cinco carriles ($> 50.08\%$) y los Asesinos sufriendo la mayor presión de bloqueo (**22.82%**) pese a un Win Rate moderado (**50.28%**); (2) la **dificultad mecánica** presenta una relación paradójica donde los campeones de baja complejidad (1–3) superan en Win Rate promedio (**51.18%**) y reciben menos bloqueos (**16.02%**) que los de alta dificultad (**50.33%** de victoria y **20.64%** de bloqueo; Spearman $\rho = -0.017, p = 0.873$); y (3) la **duración de la partida** impulsa fuertemente el oro ganado ($r = +0.665, p < 0.001$) y el daño total infligido ($r = +0.881, R^2 = 77.6\%$ frente al oro), favoreciendo en partidas largas ($> 35$ min) a Magos (**75.00%**), Tiradores (**62.96%**) y Tanques (**61.11%**).

En consecuencia, se recomienda priorizar campeones de baja y media dificultad para escalar en clasificatorias, auditar el balance bajo umbrales conjuntos (`Win Rate >= 51%` y `Ban Rate >= 25%`), asegurar fuentes de escalado tardío en las composiciones de equipo y emplear la **mediana (`3.25`)** en lugar de la media (`6.09`) para reportar el KDA individual debido a la presencia de 58 valores atípicos con 0 o 1 muerte.

---

## 3. Contexto y Pregunta Analítica

### 3.1. Planteamiento del Problema y Propósito
En el ecosistema competitivo de *League of Legends*, el equilibrio entre personajes con mecánicas, estadísticas de crecimiento y roles sumamente heterogéneos constituye un problema complejo de analítica aplicada. Tanto los equipos de diseño y balance como los jugadores competitivos toman decisiones críticas en la fase de selección y bloqueo (*draft*) apoyándose con frecuencia en percepciones subjetivas sobre la dificultad de los campeones o su popularidad, en lugar de métricas verificadas.

El propósito del proyecto es evaluar objetivamente, mediante Python (`Pandas`, `Matplotlib`, `Seaborn` y `SciPy`), cómo la especialización de rol, la complejidad mecánica y la duración del encuentro moldean los resultados competitivos, sentando una base cuantitativa reproducible para recomendaciones de selección y análisis de balance.

### 3.2. Pregunta Analítica Principal y Subpreguntas
**Pregunta analítica (EV02):**
> *«¿De qué manera la clase de rol de un campeón (Asesino, Mago, Tirador, Tanque, Luchador o Soporte), su índice de dificultad mecánica y la duración total del encuentro influyen en la variación de su tasa de victoria (Win Rate), tasa de selección (Pick Rate) y tasa de bloqueo (Ban Rate) en el metajuego clasificatorio de League of Legends?»*

**Subpreguntas analíticas:**
1. **SP1 (Clase y Rol):** ¿Cómo varían `win_rate`, `pick_rate`, `ban_rate` y `kda` entre las 6 clases de campeones y los 5 carriles del mapa?
2. **SP2 (Dificultad Mecánica):** ¿Qué relación existe entre el índice oficial de dificultad mecánica (`difficulty` de 1 a 10) y el rendimiento competitivo (`win_rate`, `pick_rate` y `ban_rate`)?
3. **SP3 (Escalado Temporal):** ¿Cómo influye la duración de la partida (`duration_min` y `rango_duracion`) en la tasa de victoria, el daño infligido y el oro obtenido según la clase del campeón?
4. **SP4 (Economía, Combate y Atípicos):** ¿Qué relación existe entre el oro acumulado, el daño infligido, la duración del encuentro y el desempeño individual (`kda_partida`), y cómo influyen los valores atípicos en las métricas?

### 3.3. Tipo de Análisis
El estudio integra un **análisis descriptivo** (medidas de tendencia central, dispersión, cuartiles y distribuciones de frecuencia), un **análisis diagnóstico** (cruces por segmentos, matrices de correlación, pruebas no paramétricas y detección formal de atípicos) y conclusiones con enfoque **prescriptivo** orientadas a decisiones de balance y selección de campeones (Provost & Fawcett, 2013).

---

## 4. Datos

### 4.1. Fuentes de Datos y Confiabilidad
Las tres fuentes originales almacenadas en `data/raw/` provienen de portales abiertos validados en la evidencia EV03:
1. **`lol_champion_meta_stats.csv`** (*Kaggle Datasets – vivovinco*): estadísticas consolidadas del metajuego competitivo por campeón y carril (`100` registros crudos). Alta cobertura de variables dependientes (`Win %`, `Pick %`, `Ban %`, `KDA`).
2. **`lol_champions_base_attributes.csv`** (*Riot Games Data Dragon / Kaggle – gyejr95*): catálogo primario oficial de atributos de fábrica y dificultad mecánica de 1 a 10 (`70` campeones únicos). Confiabilidad técnica directa al provenir de la documentación oficial del fabricante (Riot Games, 2025).
3. **`lol_ranked_matches_performance.csv`** (*Google Dataset Search / Kaggle – paololol*): registros granulares de desempeño individual en partidas clasificatorias de los parches `14.19` y `14.20` (`500` registros crudos). Alta granularidad para modelar duración, daño y oro.

### 4.2. Diccionario de Datos (Tablas Procesadas)

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
| :--- | :--- | :--- | :--- | :--- |
| `champion_name` | Nombre oficial del campeón | `string` | Cualitativa nominal | Nombre |
| `champion_class` | Clase primaria (`Fighter`, `Mage`, `Assassin`, `Marksman`, `Tank`, `Support`) | `category` | Cualitativa nominal | Categoría |
| `role` | Carril o posición (`TOP`, `JUNGLE`, `MID`, `ADC`, `SUPPORT`) | `category` | Cualitativa nominal | Posición |
| `tier` | Nivel jerárquico en el metajuego (`S+ > S > A > B > C > D`) | `category` (ord.) | Cualitativa ordinal | Nivel |
| `meta_score` | Puntaje compuesto de desempeño en el metajuego | `float32` | Cuantitativa continua | Puntos (0–100) |
| `win_rate` | Proporción de partidas ganadas en el rol | `float32` | Cuantitativa continua | Proporción / % |
| `pick_rate` | Proporción de selección del campeón | `float32` | Cuantitativa continua | Proporción / % |
| `ban_rate` | Proporción de bloqueo en fase de *draft* | `float32` | Cuantitativa continua | Proporción / % |
| `kda` | Razón `(Asesinatos + Asistencias) / Muertes` en metajuego | `float32` | Cuantitativa continua | Razón |
| `difficulty` | Índice oficial de complejidad mecánica | `int8` | Cuantitativa discreta | Puntos (1–10) |
| `rango_dificultad` | Segmentación de dificultad (`Baja 1-3`, `Media 4-6`, `Alta 7-10`) | `category` (ord.) | Cualitativa ordinal | Nivel |
| `match_id` | Identificador único de la partida | `int32` | Cualitativa nominal (ID) | Código ID |
| `win` | Resultado de la partida (`1` = Victoria, `0` = Derrota) | `int8` | Cualitativa nominal (binaria) | Binario (0/1) |
| `kills`, `deaths`, `assists` | Conteo de eliminaciones, muertes y asistencias | `int16` | Cuantitativa discreta | Eventos |
| `damage_dealt` | Daño total infligido a campeones | `int32` | Cuantitativa discreta | Puntos de daño |
| `gold_earned` | Oro total acumulado en la partida | `int32` | Cuantitativa discreta | Unidades de oro |
| `duration_min` | Duración total del encuentro | `float32` | Cuantitativa continua | Minutos (min) |
| `rango_duracion` | Tramo de duración (`Corta <25`, `Media 25-35`, `Larga >35`) | `category` (ord.) | Cualitativa ordinal | Tramo temporal |
| `dano_por_minuto` | Daño normalizado por minuto (`damage_dealt / duration_min`) | `float32` | Cuantitativa continua | Daño / min (DPM) |
| `oro_por_minuto` | Oro normalizado por minuto (`gold_earned / duration_min`) | `float32` | Cuantitativa continua | Oro / min (OPM) |
| `kda_partida` | Desempeño individual `(kills + assists) / max(deaths, 1)` | `float32` | Cuantitativa continua | Razón |
| `patch` | Versión del parche clasificatorio (`14.19`, `14.20`) | `category` | Cualitativa ordinal | Versión |

### 4.3. Resumen de Preparación y Limpieza (EV05 a EV07)
Partiendo del diagnóstico de calidad de la EV05 (`notebooks/data_quality.ipynb`) y el pipeline modular con `.pipe()` de la EV07 (`notebooks/data_preparation.ipynb`), se ejecutaron cinco intervenciones críticas:
1. **Deduplicación en metajuego:** Se eliminaron 4 pares secundarios repetidos de `(Name, Role)` (*Akali MID, Aurelion Sol MID, Cho'Gath TOP, Diana JUNGLE*), conservando **96 registros únicos**.
2. **Filtrado de partidas canceladas (*remakes*):** Se excluyeron 3 registros con `duration_sec < 300` (213 s, 217 s y 234 s), consolidando **497 partidas clasificatorias válidas**.
3. **Normalización de llaves y tipos:** Se creó la llave alfanumérica `champion_key` sin apóstrofos ni espacios para resolver las 7 discrepancias entre `id` y `name`; los porcentajes en texto se convirtieron a `float32` y las variables categóricas a `category`, logrando ahorros de memoria de entre **28.6% y 52.8%**.
4. **Imputación justificada:** Los 4 nulos de `Class` se recuperaron desde `base_attributes['tags']`, `Tier` con la moda (`'A'`), `mp`/`mpperlevel` con `0.0` en los 5 campeones sin maná, `role` con el rol principal del campeón y `damage_dealt` con la mediana del campeón y carril (**0 valores nulos finales**).
5. **Integración relacional validada:** Mediante `pd.merge(..., validate='m:1', indicator=True)` con **100% de coincidencia (`both: 96` y `both: 497`)**, se generaron los datasets definitivos `data/processed/lol_champions_consolidated.parquet` (`96 × 31`) y `data/processed/lol_master_analytics.parquet` (`497 × 40`).

---

## 5. Metodología

### 5.1. Herramientas y Técnicas Analíticas
Todo el flujo analítico se implementó de forma reproducible en `notebooks/analytical_report.ipynb` empleando **Python 3.12**:
* **Manipulación y agregación:** `Pandas` (`describe`, `value_counts`, `groupby`, `agg`, `pivot_table`, `pd.cut`) y `NumPy` (McKinney, 2022).
* **Visualización estadística:** `Matplotlib` (Hunter & Droettboom, 2019) y `Seaborn` (Waskom, 2021), seleccionando cada geometría conforme a la correspondencia tipo de variable–gráfica fundamentada en la EV08 (barras horizontales para cualitativa nominal, histograma + KDE para cuantitativa continua, mapa de calor para cruces categóricos, boxplot + stripplot para cuantitativa por categoría ordinal, gráfico de líneas para evolución temporal y diagrama de dispersión para relación entre dos cuantitativas).
* **Estadística inferencial y detección de atípicos:** `SciPy` (`scipy.stats`) para coeficientes de correlación de Pearson ($r$) y Spearman ($\rho$), prueba no paramétrica de Kruskal-Wallis ($H$) y criterio formal de valores atípicos $1.5 \times \text{IQR}$ (Han et al., 2022).

### 5.2. Uso Estratégico y Responsable de la Inteligencia Artificial
Se utilizaron asistentes de inteligencia artificial (**Google Gemini** y **OpenAI ChatGPT**) como apoyo transversal en los 11 apartados documentados en la bitácora [`prompts.md`](../prompts.md), aplicando **9 técnicas de ingeniería de prompts** (rol, contexto estructurado, formato de salida, restricciones, *few-shot*, paso a paso, encadenamiento, refinamiento iterativo y autoverificación). En apego al principio de uso responsable, nunca se entregaron datos sensibles ni se permitió a la IA inventar cifras: cada bloque de código fue ejecutado localmente, cada métrica fue contrastada contra las salidas reales del notebook y las visualizaciones fueron auditadas visualmente para corregir defectos (por ejemplo, el desajuste de orden alfabético en las barras categóricas de la Figura 1 y el desplazamiento de cajas en Seaborn en la Figura 4).

---

## 6. Resultados

### 6.1. Análisis Univariado
Las medidas de tendencia central y dispersión calculadas en `notebooks/analytical_report.ipynb` revelan un metajuego muy acotado en tasa de victoria (**media 50.59%**, **mediana 50.54%**, **DE 2.21%**, rango **46.80%–54.36%**), pero altamente disperso en tasa de bloqueo (**media 19.96%**, **mediana 19.85%**, **DE 11.07%**, rango **0.40%–38.30%**). En las **497 partidas clasificatorias válidas**, la muestra mantiene un equilibrio exacto entre victorias (**49.90%**) y derrotas (**50.10%**) y entre parches `14.19` (**49.90%**) y `14.20` (**50.10%**), con un daño medio de **30,839 puntos** (mediana **30,712**) y un oro promedio de **16,516 unidades** (mediana **16,472**).

![Figura 1. Distribución de Asignaciones Campeón-Rol por Clase en el Metajuego](figures/champion_class_distribution.png)

*Interpretación Figura 1:* Los **Luchadores (`Fighter`)** concentran el **28.1%** de las asignaciones del metajuego (27 de 96 registros), seguidos por **Magos (`19.8%`, 19)** y **Tiradores (`18.8%`, 18)**, mientras que **Asesinos** y **Soportes** representan el **10.4%** cada uno (10 registros). Esta concentración refleja la flexibilidad posicional de los luchadores para desempeñarse en múltiples carriles.

![Figura 2. Distribución de la Duración de Partidas Clasificatorias Válidas](figures/match_duration_distribution.png)

*Interpretación Figura 2:* La duración de las partidas válidas presenta una distribución simétrica entre **22.00 y 42.97 minutos**, con una media de **32.40 min** y una mediana de **32.32 min** (DE **6.05 min**). Predominan las partidas **Medias de 25–35 min (`48.29%`, 240)** y **Largas > 35 min (`37.02%`, 184)**, sumando un **85.31%** de encuentros por encima de los 25 minutos, frente a solo un **14.69%** de partidas cortas ($< 25$ min, 73).

### 6.2. Análisis Bivariado y por Segmentos

#### Balance Competitivo por Clase y Rol (SP1)

| Clase de Campeón | Asignaciones | Campeones Únicos | Win Rate (%) | Pick Rate (%) | Ban Rate (%) | KDA Medio | Meta Score |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Marksman** | 18 | 11 | **51.54%** | 8.54% | 22.44% | **2.94** | 67.89 |
| **Mage** | 19 | 15 | **50.65%** | 10.69% | 16.07% | 2.89 | 66.40 |
| **Fighter** | 27 | 19 | **50.56%** | 9.66% | 20.72% | 2.66 | 67.16 |
| **Assassin** | 10 | 8 | **50.28%** | 8.86% | **22.82%** | 2.80 | 64.73 |
| **Tank** | 12 | 9 | **50.17%** | **11.90%** | 20.72% | 2.52 | **71.71** |
| **Support** | 10 | 8 | **49.69%** | 10.53% | 17.06% | 2.91 | 62.83 |

![Figura 3. Mapa de Calor: Tasa de Victoria Promedio por Clase de Campeón y Rol](figures/winrate_by_class_and_role_heatmap.png)

*Interpretación Figura 3:* El mapa de calor confirma una fuerte interacción entre clase y carril. Los **Tiradores (`Marksman`)** lideran el promedio general (**51.54%**) y alcanzan **52.14%** en `ADC` y **53.19%** en `MID`. Los **Luchadores (`Fighter`)** son la única clase que supera el 50% en los cinco carriles del mapa (**50.08%** en `TOP` hasta **53.82%** en `SUPPORT`). En contraste, los **Asesinos (`Assassin`)** presentan la mayor tasa de bloqueo promedio (**22.82%**) y destacan en `JUNGLE` (**51.26%**), pero caen a **47.88%** en `ADC`.

#### Dificultad Mecánica frente a Rendimiento Competitivo (SP2)

| Rango de Dificultad | Asignaciones | Campeones Únicos | Win Rate Media (%) | Win Rate Mediana (%) | Pick Rate (%) | Ban Rate (%) | KDA Medio |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Baja (1–3)** | 16 | 12 | **51.18%** | **51.48%** | 9.91% | **16.02%** | 2.78 |
| **Media (4–6)** | 49 | 34 | **50.57%** | 50.40% | 9.33% | **20.82%** | **2.81** |
| **Alta (7–10)** | 31 | 24 | **50.33%** | 50.22% | **10.92%** | **20.64%** | 2.73 |

![Figura 4. Distribución de Win Rate y Ban Rate según Rango de Dificultad Mecánica](figures/winrate_by_difficulty_boxplot.png)

*Interpretación Figura 4:* Los campeones de **Baja Dificultad (1–3)** registran la mayor media (**51.18%**) y mediana (**51.48%**) de Win Rate, superando a los de Media (**50.57%**) y Alta Dificultad (**50.33%**). Tanto la correlación de Spearman ($\rho = -0.0165, p = 0.8733$) como la prueba de Kruskal-Wallis ($H = 1.6702, p = 0.4338$) confirman que una mayor dificultad mecánica no proporciona una ventaja estadística en tasa de victoria. No obstante, los campeones de dificultad Media (**20.82%**) y Alta (**20.64%**) concentran tasas de bloqueo notablemente superiores a las de Baja Dificultad (**16.02%**; Spearman $\rho = +0.1503, p = 0.1437$).

#### Escalado Temporal según Duración de la Partida (SP3)

![Figura 5. Curvas de Escalado Temporal por Clase según Duración de la Partida](figures/scaling_winrate_by_duration_lines.png)

*Interpretación Figura 5:* Al comparar los tres tramos de duración en las 497 partidas válidas, en el tramo largo ($> 35$ min, oro promedio entre **17,806 y 19,027 unidades**) las clases de escalado y control grupal dominan el resultado: **Magos (`75.00%`, n = 32)**, **Tiradores (`62.96%`, n = 27)** y **Tanques (`61.11%`, n = 36)**, frente a **Luchadores (`39.22%`)** y **Soportes (`26.32%`)**. Adicionalmente, el panel derecho evidencia una caída sistemática del daño por minuto (`DPM`) en todas las clases a medida que se prolonga el encuentro (por ejemplo, de **1,251.2** a **862.0 DPM** en Tiradores y de **1,200.8** a **834.4 DPM** en Asesinos).

#### Relación Economía–Combate y Análisis de Valores Atípicos (SP4)

![Figura 6. Relación entre Oro Ganado y Daño Total Infligido por Tramo de Duración](figures/gold_vs_damage_scatter.png)

*Interpretación Figura 6:* El diagrama de dispersión revela una correlación lineal positiva muy fuerte y altamente significativa entre el oro total acumulado y el daño total infligido ($r = +0.8806, R^2 = 77.6\%, p = 1.07 \times 10^{-162}$), respaldada por la fuerte asociación entre la duración de la partida y el oro ganado ($r = +0.6652, p = 8.47 \times 10^{-65}$). Asimismo, el oro por minuto decrece con la duración ($r = -0.7065, p < 0.001$).

**Análisis de valores atípicos ($1.5 \times \text{IQR}$):** Ninguna de las variables base (`win_rate`, `pick_rate`, `ban_rate`, `duration_min`, `gold_earned`, `damage_dealt`, `dano_por_minuto`) presenta valores atípicos tras el filtrado de *remakes*. En contraste, `kda_partida` registra **58 valores atípicos superiores a 14.50 (11.7% de las partidas)**, de los cuales **55 casos (94.8%)** ocurren con `0` muertes (29 casos) o `1` muerte (26 casos). Estos registros extremos elevan la media aritmética del KDA en **+56.2%** (de **3.90** sin atípicos a **6.09** con atípicos), frente a una **mediana robusta de 3.25**.

---

## 7. Respuesta a la Pregunta Analítica y Hallazgos Clave

### 7.1. Respuesta a la Pregunta Analítica
La clase de rol, la dificultad mecánica y la duración del encuentro influyen de manera clara y diferenciada sobre el rendimiento competitivo en *League of Legends*: la **clase y el carril** condicionan tanto la eficacia como la versatilidad, con los Tiradores liderando la tasa de victoria (**51.54%**, **52.14%** en `ADC`), los Luchadores manteniendo un rendimiento positivo en los cinco carriles ($> 50.08\%$) y los Asesinos registrando la mayor tasa de bloqueo (**22.82%**) pese a un Win Rate global de **50.28%**; la **dificultad mecánica** muestra una paradoja competitiva donde los campeones sencillos (1–3) promedian más victorias (**51.18%**) y menos bloqueos (**16.02%**) que los de alta complejidad (**50.33%** de victoria y **20.64%** de bloqueo; $\rho = -0.017, p = 0.873$); y la **duración del encuentro** amplifica los recursos económicos ($r = +0.665$ con el oro; $r = +0.881$ entre oro y daño), inclinando las partidas largas ($> 35$ min) a favor de Magos (**75.00%**), Tiradores (**62.96%**) y Tanques (**61.11%**).

### 7.2. Hallazgos Clave
1. **El rendimiento depende del binomio `(clase, rol)` más que de la clase aislada:** Sacar a una clase de su rol nativo genera caídas superiores a 3 puntos porcentuales (Asesinos caen de **51.26%** en Jungla a **47.88%** en ADC), mientras que los Luchadores superan el 50% en los 5 carriles. *Implicación:* cualquier sistema recomendador de *draft* debe evaluar pares campeón-carril.
2. **Paradoja de la dificultad y sesgo perceptivo en bloqueos:** Los campeones de Baja Dificultad ganan más en promedio (**51.18%**) que los de Alta Dificultad (**50.33%**), pero reciben 4.62 puntos porcentuales menos de bloqueos (**16.02%** vs. **20.64%**). *Implicación:* las decisiones de bloqueo en clasificatorias están sesgadas por frustración perceptiva y no por eficiencia estadística.
3. **Dominio económico y escalado en el tramo dominante del juego:** El oro acumulado explica el **77.6%** de la variabilidad del daño infligido ($r = +0.881$) y el **85.31%** de las partidas válidas excede los 25 minutos (mediana **32.32 min**), otorgando ventaja decisiva en partidas $> 35$ min a Magos, Tiradores y Tanques. *Implicación:* subestimar el escalado tardío penaliza severamente la tasa de victoria.
4. **Sensibilidad del KDA a valores atípicos con cero muertes:** Los 58 valores atípicos de `kda_partida` ($> 14.50$) distorsionan la media (+56.2%, de **3.90** a **6.09**) respecto a la mediana (**3.25**). *Implicación:* la mediana y el rango intercuartílico deben ser los indicadores estándar en reportes de desempeño individual.

---

## 8. Recomendaciones

1. **Optimización de selección (*drafting*) para jugadores clasificatorios:** Priorizar campeones de **Baja Dificultad (1–3)** con alto Win Rate y baja tasa de bloqueo (como *Miss Fortune ADC* `54.18%` o *Fiora TOP* `53.73%`) para maximizar consistencia operativa y reducir errores mecánicos, reservando los bloqueos para campeones que combinen alta tasa de victoria y alta presencia.
2. **Monitoreo de balance con alertas bivariadas (`Win Rate >= 51%` y `Ban Rate >= 25%`):** Para equipos de balance de videojuegos, auditar prioritariamente los 15 pares campeón-rol que exceden simultáneamente ambos umbrales (ej. *Cho'Gath TOP* `54.36% WR / 30.30% BR`, *Kai'Sa MID* `53.19% WR / 33.50% BR`), evitando aplicar *nerfs* únicamente por alta tasa de bloqueo cuando el Win Rate es inferior al 50%.
3. **Estrategia de composición orientada al juego medio y tardío (25–43 min):** Dado que el 85.31% de los encuentros supera los 25 minutos, estructurar composiciones con al menos un hiper-escalador de daño sostenido (`Marksman` o `Mage`) respaldado por una primera línea resistente (`Tank` o `Fighter`) para capitalizar la ventana $> 35$ min.
4. **Estándar de métricas robustas en el tablero analítico (enfoque ADSO):** En la implementación del prototipo interactivo en Streamlit, reemplazar promedios simples de KDA por medianas y percentiles (Q1, Q2, Q3) e incorporar gráficos de dispersión `oro vs. daño` como indicador de eficiencia en combate.

---

## 9. Limitaciones y Próximos Pasos

### Limitaciones
* **Cobertura muestral y temporal:** El análisis cubre 70 campeones (96 asignaciones campeón-rol) y 497 partidas clasificatorias válidas correspondientes a un corte transversal de dos parches (`14.19` y `14.20`), lo cual limita la generalización a cambios drásticos entre temporadas y reduce el tamaño de submuestra en celdas específicas (como Magos en partidas $< 25$ min, $n = 7$).
* **Variables contextuales ausentes:** Los datasets no incluyen segmentación por división competitiva (ELO, de Hierro a Retador) —donde la curva de recompensa de la dificultad mecánica podría diferir—, ni métricas de sinergia entre los 5 integrantes del equipo u objetivos estratégicos del mapa (torres, dragones y Barón Nashor).

### Próximos Pasos
1. Ampliar la ingesta automatizada mediante consultas multi-parche a la API oficial de Riot Games segmentadas por división competitiva (ELO).
2. Integrar variables de objetivos del mapa y composiciones aliadas/rivales para entrenar un modelo predictivo de probabilidad de victoria (`Scikit-Learn`).
3. Desarrollar y desplegar un panel interactivo en **Streamlit** que consuma directamente `data/processed/lol_master_analytics.parquet` y `lol_champions_consolidated.parquet` para recomendación dinámica de campeones por carril.

---

## 10. Referencias Bibliográficas (Normas APA 7.ª Edición)

Google. (2026). *Gemini* (Versión 2.5 Pro) [Modelo de lenguaje grande]. https://gemini.google.com/

Gyejr95. (2022). *League of Legends Champion Stats and Base Attributes* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/gyejr95/league-of-legends-champion-stats

Han, J., Kamber, M., & Pei, J. (2022). *Data mining: Concepts and techniques* (4th ed.). Morgan Kaufmann.

Hunter, J. D., & Droettboom, M. (2019). *Matplotlib: Visualization with Python*. Matplotlib Development Team. https://matplotlib.org/

McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3rd ed.). O’Reilly Media.

OpenAI. (2026). *ChatGPT* (Versión GPT-4o) [Modelo de lenguaje grande]. https://chat.openai.com/

Paolo [paololol]. (2018). *League of Legends Ranked Matches (180,000+ Records)* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/paololol/league-of-legends-ranked-matches

Provost, F., & Fawcett, T. (2013). *Data science for business: What you need to know about data mining and data-analytic thinking*. O’Reilly Media.

Riot Games. (2025). *Data Dragon – Champion Static Data Documentation*. Riot Developer Portal. https://developer.riotgames.com/docs/lol

Servicio Nacional de Aprendizaje [SENA]. (2024). *Manual de estilo y normas de presentación de trabajos escritos (Normas APA 7.ª edición)*. https://www.sena.edu.co/

Vinco, V. [vivovinco]. (2023). *League of Legends Champion Stats* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/vivovinco/league-of-legends-champion-stats

Waskom, M. L. (2021). Seaborn: Statistical data visualization. *Journal of Open Source Software*, *6*(60), 3021. https://doi.org/10.21105/joss.03021

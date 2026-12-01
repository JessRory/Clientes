INCIDENTE — Dataset corrupto descartado

Fecha: [31/10/2026]

Dataset: [Telco_Customer_Churn_Expanded.xlsx] — 15.043 filas, 7.043 clientes únicos

Problema: 8.000 filas inyectadas con perturbación aleatoria de columnas

Detección: customerid.duplicated().sum() == 8000 (duplicated(). Duplicados de fila dio 0)

Confirmación: comparación con IBM Telco Customer Churn original (7.043 filas)

Decisión: descartar el corrupto y trabajar con el original

Lección: verificar procedencia del dataset antes de diseñar estrategias;

         chequear duplicados a nivel de entidad, no solo de fila.



Fecha: [01/11/2026]

Dataset: [Telco_Customer_Churn_IBM_original.csv] — 7.043 clientes únicos

Análisis del "target":

Clase mayoritaria = 73.32%.

Clase minoritaria = 26.68%.

Ratio de desbalanceo = 2.77 a 1.

1. Existe un "desbalanceo moderado" -> stratify=y OBLIGATORIO .
2. Usar "class weights" si el modelo lo permite.
3. Evaluar con F1-Score, Precision, Recall, ROC-AUC, PR-AUC.
4. No usar técnicas de remuestreo para no hacer más complejo el problema o crear "datos artificiales".
5. Monitorear con especial cuidado el recall de la clase minoritaria.
6. COSTO DEL ERROR: Monitorear con cuidado la matriz de confusión. Al ser un problema de "churn", consideamos que el falso negativo es más problemático que el falso positivo: Si la predicción es que un cliente se queda, pero luego se va, es una pérdida de cliente no detectada, que es peor que incentivar a un cliente que no se va a ir dado que eso le puede hacer ser incluso más fiel.

Análisis preliminar del dataset:

Encontradas 11 filas con totalcharges = "".

Todas tienen ternure = 0 (clientes nuevos).

Todos tienen churn = no (no se han ido).

Se decide eliminarlas: Es información incompleta sin valor predictivo con un impacto casi nulo en el conjunto de datos: 11 / 7043 = 0.16% (estadísticamente irrelevante).

Cheklist final antes  del split:

Filas restantes: 7032

RangeIndex(start=0, stop=7032, step=1)

El número total de columnas en el dataset (incluyendo la variable objetivo) es de: 21

Parámetros del split:

Test_size = 0.2

random:state = 42

Sttratify = y

Decisiones de diseño:

1. Separar customerid y luego guardarla en disco para recuperarla al final del preoceso--> Aísla los IDs de las features; imposible que entren en el modelo y tener Data Leakage.

    1.1. Se comprueba que los valores guardados coinciden en cantidad y en el primer y último elemento con los del dataset original. Coincide plenamente.

    1.2. Recordar que se ha gaurdado la columna de los ID's sin el índice.

2. Cambiar churn a numérica antes del split, porque es determinista--> Es transformación determinista (regla conocida); no hay leakage.

3. Gardar los datos finales, porque como se va a usar random_state = 42, podremos reproducir las particiones siempre que queramos--> Reproducibilidad garantizada; podremos rehacer el split cuando queramos.

Después del split:

1. Se eliminan de la lista de variables categóricas, tanto customid como churn para evitar fuga de datos.

2. DECISIONES SOBRE UMBRALES:

DECISIONES DE UMBRALES<br>
├UMBRALES OPERATIVOS<br>
├── Categoría rara: 1% del total (≈70 filas en train)
│   ├── Accion: Agrupar en 'Other'<br>
│   └── Justificación: Reducción dimensionalidad sin perder observaciones<br>
├── Outliers IQR: factor 1.5× (Tukey, 1977)<br>
│   ├── Accion: Registrar y documentar contexto<br>
│   └── Nota: tenure y totalcharges tienen sesgo natural esperado<br>
└── Principio ético: Todas las exclusiones documentadas (ASA 2022)<br>

Fecha: [07/11/2026]

Auditoría tabular de TRAIN (una vez restaurada la estructura del paquete e
integrada la ruta Bernoulli):

1. VARIABLES NUMÉRICAS (X_train):
   - seniorcitizen: detectada como binaria 0/1 → ruta Bernoulli automática.
     p = 0.1618, q = 0.8382, ratio = 5.18:1 (~1 de cada 6 es senior).
     Métricas continuas a None (no aplican). Un solo warning informativo.
   - tenure: media 32.56, mediana 29.0, CV 0.754, skew 0.237, curtosis -1.39,
     0 outliers (límites [-61.5, 126.5]).
   - monthlycharges: media 65.0, mediana 70.6, CV 0.463, skew -0.23,
     curtosis -1.255, 0 outliers.
   - totalcharges: media 2301.8, mediana 1410.3, CV 0.989, skew +0.954
     (rozando el umbral de warning), 0 outliers (límites [-4670, 8884]).
   - Nota de lectura: el DataFrame fusiona dos rutas de salida (Bernoulli y
     continua); los NaN de cada fila son "no aplica", no errores.

2. VARIABLES CATEGÓRICAS (X_train):
   - Sin nulos y sin niveles raros en ninguna variable.
   - Cardinalidad entre 2 y 4 → One-Hot viable sin riesgo de dispersión.
   - Dominancias: dependants ~70% 'No' (moderada), phoneservice ~90% 'Sí'
     (severa).
   - HALLAZGO ESTRUCTURAL: 7 variables (multiplelines, onlinesecurity,
     onlinebackup, deviceprotection, techsupport, streamingtv,
     streamingmovies) contienen niveles 'No internet service' /
     'No phone service' que NO aportan información: son dependencia
     estructural de internetservice/phoneservice.
     → DECISIÓN PENDIENTE: colapsar esos niveles a 'No' antes de dummificar.
   - Redondeo de distribuciones a 4 decimales (legibilidad) aplicado en
     analiza_categoricas y analiza_target; tolerancia de suma en tests
     ajustada a ±1e-4.

3. TARGET (analiza_target sobre train):
   - Durificación del método: nulos en target = ValueError (no imputable),
     eliminados campos muertos 'Nulos'/'Porcentaje nulos', return robusto
     con pd.DataFrame([resultados]).
   - Ratio de desbalanceo en train: 2.76 (vs 2.77 del dataset completo)
     → ESTRATIFICACIÓN CERTIFICADA.
   - Cuota mayoritaria 0.7342; distribución {0: 0.7342, 1: 0.2658}.
   - Sin warnings del target (limpio, coherente con la limpieza previa).
   - Regla de uso registrada: estadísticas para decisiones SOLO de train;
     mirar test únicamente para auditar el split.

Fecha: [08/11/2026]

EDA VISUAL — BLOQUE A (formas de las numéricas):

1. monthlycharges: NO bimodal sino trimodal, estructurada por segmento de
   servicio (confirmado con histplot condicionado por internetservice):
   - ~20€: cohort solo-teléfono (internetservice = 'No'), pico dominante.
   - ~35-60€: territorio DSL (con sub-nicho básico ~25-30€).
   - ~65-110€: meseta de fibra.
   - Naturaleza: variable COMPUESTA por tarificación aditiva (base +
     módulos). Los momentos globales describen la mezcla, no los segmentos.

2. totalcharges: skew original +0.95 (cola derecha severa). Con log1p:
   skew -0.75 → el log elimina la cola pero SOBRE-corregi­ra­: revela
   bimodalidad (mezcla de poblaciones: nuevos ~e⁴≈55€ vs veteranos
   ~e⁸·⁷≈6000€). Conclusión: la asimetría es estructura de mezcla, no
   defecto de escala; ninguna transformación monótona la gaussianizará.
   → DECISIÓN APLAZADA CON CRITERIO: log1p candidata para modelos
   sensibles a escala; alternativas (Box-Cox, Yeo-Johnson, discretización)
   según modelo final. Nota técnica: usar log1p (no log) por los posibles 0.

3. tenure: pico de recién llegados (0-10 meses, ~1150 clientes) + espiga
   en 72 meses (~770, casi totalmente azul-no-churn: contratos two-year
   encadenados) + valle central (20-55 meses).

   TESIS UNIFICADA DEL BLOQUE A: el dataset no es una población homogénea,
   es superposición de segmentos (nuevos/veteranos × teléfono/DSL/fibra).
   Esto explica las curtosis negativas, la bimodalidad del log y la espiga.

EDA VISUAL — BLOQUE B (cruces con el target):

HALLAZGO #1 — tenure × churn:
   - Proporción de churn ~53% en los primeros meses, decaimiento
     EXPONENCIAL (no lineal) hasta ~5% en veteranos.
   - El riesgo se concentra en los primeros ~6 meses.
   - Implicación: Pearson infraestimará esta relación (curvatura);
     considerar transformación inversa/log si el modelo es lineal;
     los árboles la capturan nativamente.
   - Negocio: programa de retención enfocado a los primeros meses.

HALLAZGO #2 — contract × churn:
   - Month-to-month: ~43% | One-year: ~11% | Two-year: ~3%.
   - Gradiente ~14x entre extremos. Month-to-month es además el contrato
     más común (~1750 de train) → el segmento peligroso es numeroso.
   - Nota: sin KDE en categóricas (interpola entre categorías como si
     fueran numéricas: curva ficticia).

HALLAZGO #3 — internetservice × churn:
   - Fibra churna claramente por encima de DSL y sin-internet.
   - Hipótesis: la fibra atrae perfiles nuevos + month-to-month + precio
     alto (combinación de factores, no "la fibra es mala").
   - Verificación fina pendiente (paso 2.4): ¿churna la fibra dentro de
     cada nivel de contract/tenure?

HALLAZGO #4 — monthlycharges × churn:
   - Relación NO monotónica, estructurada por segmento:
     ~7-8% en zona solo-teléfono (~20€), ~25-40% en franja fibra
     (70-110€), intermedio (~18%) en zona DSL (~55-65€).
   - La señal de precio es en gran parte eco del segmento de servicio.
   - Predicción para 2.3: Pearson dará r moderado; la dummie
     internetservice_Fiber superará a monthlycharges como predictor.

META-HALLAZGO #5:
   - Los 4 fenómenos son probablemente UNA sola historia: el perfil de
     riesgo compuesto es "cliente nuevo + month-to-month + fibra cara".
   - Esperamos bloque de correlaciones altas ENTRE esas features
     (tenure, contract, internetservice, monthlycharges): no serán
     hallazgos independientes sino manifestaciones del mismo fenómeno.
   - Verificación barata pendiente: crosstab internetservice × contract
     (normalizado por columnas) para documentar la sobre-representación.

PLAN APROBADO PARA CORRELACIONES (paso 2):<br>
   2.1. Colapsar 'No internet service' → 'No' y 'No phone service' → 'No'
        en train (mapa fijo, determinista).<br>
   2.2. Dummificar One-Hot en X_train (aprende columnas); en test se
        aplicarán LAS MISMAS columnas en el mismo orden (plantilla de
        train). y_train/y_test NO se dummifican.<br>
   2.3. Pearson + Spearman con el target → ranking por |r| + heatmap.
        Spearman como contraste robusto con totalcharges (sesgo).
        Recordar: Pearson = tamiz orientativo, no oráculo (relaciones
        no lineales ya documentadas en tenure y monthlycharges).<br>
   2.4. Cruces visuales de validación sobre candidatas top:
        - ¿Dentro de month-to-month, churna más la fibra que el DSL?
        - ¿Dentro de tenure alto, churna más el month-to-month?<br>
   - Sorpresas a vigilar fuera del bloque conocido: paymentmethod
     (electronic check), paperlessbilling, onlinesecurity.<br>
Fecha: [10/11/2026]

CORRELACIONES — PASO 2 (2.1 y 2.2):

1. COLAPSO DE NIVELES REDUNDANTES (2.1):
   - Mapa definido contra los valores REALES del dataset:
     {'Nointernetservice': 'No', 'Nophoneservice': 'No'}
   - Aplicado con .replace() a las 7 columnas de servicios
     (multiplelines, onlinesecurity, onlinebackup, deviceprotection,
     techsupport, streamingtv, streamingmovies).
   - Verificación: cardinalidad de las 7 bajó de 3 a 2.

   LECCIONES:
   - El mapa debe escribirse tras inspeccionar unique(), nunca de
     memoria: los valores post-limpieza del proyecto Clientes son
     'Nointernetservice' (sin espacios), no 'No internet service'.
   - .map() con dict es de Series, no de DataFrame (applymap deprecado);
     para sustituciones con dict en DataFrames: .replace().
   - .replace() no avisa cuando no encuentra nada → la verificación
     nunique() post-operación es OBLIGATORIA (hoy salvó el análisis).

2. DUMMIFICACIÓN (2.2):
   - pd.get_dummies(X_train, drop_first=False) → 38 columnas
     (dimensionalidad de referencia para el modelo futuro).
   - DECISIÓN DE HERRAMIENTA POR FASE: get_dummies para EDA (sin estado,
     desechable); para modelado se usará OneHotEncoder de sklearn en
     Pipeline (fit en train almacena el esquema; transform lo aplica
     idéntico a test, handle_unknown para niveles nuevos). Ambas son
     implementaciones de la misma técnica (One-Hot); la diferencia es
     la garantía train/test, no la salida.
   - El target NO se dummifica.

Fecha: [11/11/2026]

CORRELACIONES — PASO 2.3 (ranking):

1. INCIDENTE — DOBLE corr():
   - Síntoma: contract_Monthtomonth con r=0.78 (implausible con las
     tasas reales de churn ~43% en MtM) y pares espejo de binarias
     con |r| distinto (matemáticamente imposible).
   - Causa: corr() aplicado DOS veces (corr de la matriz de
     correlaciones) → correlaciones-de-correlaciones, números sin
     interpretación con magnitudes infladas. Además un sort_values
     en medio rompía la simetría de la matriz (heatmap con ejes
     desordenados).
   - Regla: del DataFrame crudo al target hay UN solo corr(); la
     matriz resultante es un objeto final, no intermedio recicable.
   - La detección fue por coherencia interna (valor imposible contra
     lo visto en los cruces del EDA visual).
   - Nota: pandas no avisa en esta familia de errores; solo los
     números mienten. La verificación cruzada contra evidencia
     previa es la única defensa.

2. RANKING FINAL POR |r| (PEARSON, sobre números limpios):
   1. contract_Monthtomonth   0.4117
   2. tenure                  0.3517
   3. internetservice_Fiberoptic  0.3064
   4. paymentmethod_Electroniccheck  0.3053
   5. contract_Twoyear        0.3018 (espejo protector, signo negativo)
   6. internetservice_No      0.2274
   7. totalcharges            0.1980
   8. monthlycharges          0.1935
   9. paperlessbilling        0.1885 (par espejo)
   10. onlinesecurity         0.1752 (par espejo)
   11. dependents             0.1712 | partner 0.1543 | seniorcitizen 0.1510
   ...
   Cola: phoneservice (0.009), gender (0.006) → candidatas a descarte.

   LECTURAS:
   - El top-5 reproduce EXACTAMENTE la historia del EDA visual
     (hallazgos #1-#4): el EDA dio un modelo mental correcto.
   - Bloque colineal confirmado (meta-hallazgo #5): fibra, electronic
     check, monthlycharges y paperlessbilling juntos en el top.
   - Cluster demográfico real: dependents/partner/seniorcitizen
     (perfiles "persona sola" churnan más) — no estaba en la agenda.
   - Patrón de negocio: seguridad/soporte (anclaje) retiene;
     streaming/entretenimiento no discrimina (0.05-0.07).
   - Pearson con tenure 0.3517: coherente con la infraestimación
     prevista por la curvatura (hallazgo #1). Contraste con Spearman
     y MI pendiente/opcional.

CORRELACIONES — PASO 2.4 (desambiguación condicional):

   Pregunta: ¿las variables del top aportan señal PROPIA o son eco
   unas de otras?

   - Internetservice DENTRO de month-to-month (contract fijo):
     Fiberoptic 55.0% | DSL 32.5% | No 19.0% de churn
     → internetservice aporta señal propia (no es eco de contract).
   - Contract DENTRO de fibra (servicio fijo):
     MtM 55.0% | Oneyear 18.5% | Twoyear 7.2% de churn
     → contract aporta señal propia (no es eco del servicio).
   - Ambas celdas coinciden en el grupo fibra×MtM (55%): el punto
     más caliente del dataset (compromiso cero + servicio caro).

   HALLAZGO #6: contract e internetservice son predictores
   independientes con solape parcial; ambos merecen sitio en el modelo.

   MICRO-LECCIÓN: los filtros por valores categóricos deben usar los
   valores reales post-limpieza ('Monthtomonth', no 'Month-to-month');
   un filtro vacío produce tablas vacías, no errores (visible vía
   crosstab vacía). Hábito: unique() antes de cualquier literal.

PLAN PARA MODELADO (a desarrollar):

   1. Protocolo de evaluación ANTES de cualquier modelo:
      - Métricas: F1/Recall orientados al FN (costo del error del LOG
        01/11), PR-AUC como visión global.
      - CV estratificado, random_state=42.
      - Baseline: DummyClassifier (predecir todo "no churn").
   2. Tanda corta de familias: regresión logística (lineal),
      árbol de decisión, ensemble de árboles (RF/XGBoost).
      Hiperparámetros por defecto en la primera pasada (censo,
      no producto final).
   3. El EDA apunta hacia árboles (no linealidad de tenure,
      interacciones contract×internetservice, umbrales naturales),
      pero decide la comparación empírica.
   4. Preprocesamiento: colapso (mapa fijo) + OneHotEncoder en
      Pipeline (fit train / transform test).
   5. Validación del ganador: matriz de confusión + SHAP;
      comparar importancia del modelo con el ranking |r| del 2.3
      (contradicción grosera → sospechar leakage/mal ajuste).
   6. Opcional: Mutual Information como contraste no paramétrico del
      ranking (expectativa: monthlycharges infra-ponderada por Pearson
      por su relación no monotónica).


# Plan de Modelado — Dataset de abandono de clientes:

Registro de decisiones y plan de trabajo. Última actualización: 16/11/2026.

## Contexto

- Clasificación binaria (churn: sí/no) con desbalanceo moderado (~2.77:1).
- Sin técnicas de remuestreo (oversampling/undersampling): se aborda el desbalanceo con `stratify=y`, `class_weight="balanced"` y elección de métricas adecuada.
- Todo el preprocesado (imputaciones, colapso de 'No internet service' → 'No', One-Hot, escalado) se integra en un **Pipeline** (con `ColumnTransformer`) para evitar leakage: cada fold de CV ajusta sus propias transformaciones y se las aplica al fold de validación con los parámetros congelados.
- Particiones reproducibles: `random_state=42`, `stratify=y`.
- El target nunca entra en el pipeline; se limpia aparte (análisis no determinista).

## Métricas de referencia:

| Métrica | Rol |
|---|---|
| **F1-score (clase positiva)** | Métrica base de decisión |
| Recall (clase positiva) | Crítico en churn: detectar abandonos reales |
| Precision (clase positiva) | Coste de contactar clientes falsos positivos |
| PR-AUC | Comparación global robusta con desbalanceo |
| Matriz de confusión | Siempre: el F1 oculta dónde falla el modelo |

Accuracy se reporta solo para ilustrar por qué engaña con desbalanceo (ver baseline del paso 1).

## Mecánica de comparación de modelos:

- Fase base: **hiperparámetros por defecto** de scikit-learn para todos los modelos.
- **Única excepción consciente**, decidida a priori por el desbalanceo: `class_weight="balanced"` donde aplique. Documentada aquí; no se ajusta nada más mirando resultados.
- Todos los modelos se evalúan sobre **las mismas folds**: `StratifiedKFold(n_splits=5, shuffle=True, random_state=42)` idéntico para todos, con el mismo scorer (F1).
- Comparación por `cross_val_score`: media ± desviación típica por modelo.
- **Regla de empate:** empate técnico si la diferencia de medias de F1 es inferior a la dispersión (std) o menor que una tolerancia fija de **0.01**.
- Empate técnico → **parsimonia (Ley de Occam)**: gana el modelo más simple, rápido e interpretable (Regresión Logística > Árbol > Ensemble).
- GridSearchCV queda exclusivamente para el paso 6, sobre el ganador ya elegido.

## Jerarquía de métricas para declarar ganador

1. **F1-score (clase positiva)** — métrica principal, robusta con desbalanceo.
2. En empate técnico (según la regla de empate definida arriba) → **parsimonia**.
3. Métricas de apoyo en la tabla comparativa (no desempates automáticos): PR-AUC (global, independiente del umbral), Recall y Precision de la clase positiva.
4. La **matriz de confusión** se examina siempre: muestra *dónde* falla cada modelo, no decide por sí sola.

Criterios operativos adicionales si hiciera falta (tiempo de entrenamiento/inferencia, interpretabilidad): en contexto no regulado se prioriza simplicidad y velocidad ante empates.

## Plan de trabajo

### 0. Criterios definidos ANTES de mirar números
- Jerarquía de métricas y regla de empate: ya definidos en este documento.
- Prohibido modificarlos tras ver resultados.

### 1. Baseline naïve
- Lista de modelos triviales: todo-negativo, todo-positivo, estratificado aleatorio.
- Objetivo demostrativo: todo-negativo tendrá Accuracy ≈ 73% y F1 = 0 (nunca acierta la clase positiva).
- Documentarlo rápido y seguir.

### 2. Regresión logística (pipeline completo)
- Pipeline: preprocesado + modelo (`class_weight="balanced"`, `max_iter` suficiente).
- `cross_val_score` con el StratifiedKFold común → media ± std de F1 (y métricas de apoyo).
- Matriz de confusión visible.

### 3. Árbol de decisión
- Misma evaluación que el paso 2.

### 4. Ensemble (a decidir)
- Candidatos: Random Forest, Gradient Boosting.
- Misma evaluación que los pasos 2–3.

### 5. Selección del ganador
- Aplicar la jerarquía definida (F1 → tolerancia/std → parsimonia).
- Registrar la decisión y su justificación en este LOG.

### 6. GridSearchCV del ganador
- Pasar el **pipeline completo** (preprocesado + modelo) al grid: hiperparámetros de preprocesado también buscables (`prep__cat__imputer__strategy`, etc.).
- Mismo scorer (F1) y mismo splitter que la fase base.
- Lectura de resultados: `mean_test_score`, `std_test_score`, `rank_test_score`.
- El umbral se trata como hiperparámetro: se elige dentro de CV o sobre validación, **nunca mirando el test**.

### 7. Análisis de curvas con umbral 0.5
- Curvas ROC y **PR** (esta última más informativa con desbalanceo).
- Punto 7.5 (opcional): comprobar calibración de probabilidades (`CalibrationDisplay`), relevante si se usan umbrales sobre probabilidades.
- Nota conceptual: **las curvas no dependen del umbral** (la curva recorre todos los umbrales); lo que se marca es el *operating point* del umbral elegido.

### 8. Búsqueda de umbral óptimo
- Candidato: umbral que maximiza F1 sobre CV/validación, o el que satisface la restricción de negocio (p. ej. recall mínimo exigido).
- Documentar el umbral elegido y por qué.

### 9. Reevaluación con el nuevo umbral
- Sobre las **mismas curvas** (no cambian), marcar el nuevo operating point.
- Comparar tabla de métricas y matriz de confusión: umbral 0.5 vs. nuevo umbral.

### 10. Evaluación final en test — UNA SOLA VEZ
- Entrenar el modelo final (pipeline + hiperparámetros del grid + umbral elegido) con train/validación.
- Evaluar en test **una única vez**.
- Regla dura: si el resultado en test no satisface, NO se itera sobre el test. Volver a CV y reformular, reservando un test nuevo para la siguiente ronda. Iterar sobre test convierte el examen en entrenamiento encubierto.

## Tareas de cierre
- [ ] Guardar el modelo final (joblib) junto al pipeline completo.
- [ ] Documentar en este LOG: modelo ganador, hiperparámetros, umbral y métricas de test.
- [ ] Commitear y subir a GitHub.

## Decisiones pendientes
- Ensemble concreto del paso 4 (Random Forest vs Gradient Boosting).
- ¿Restricción de negocio de recall mínimo para el umbral (paso 8)?
- Verificación de correlaciones/selección de características cerrada antes del modelado.

Fecha: [19/11/2026]

MODELADO — PASO 2: PIPELINE COMPLETO DE REGRESIÓN LOGÍSTICA (montado,
pendiente de ejecución).

1. ARQUITECTURA DE LA PIPELINE (encapsulación completa):
   - Paso 1 — Colapso global: FunctionTransformer(colapsa_datos) sobre
     TODO X (antes del reparto por columnas). Decisión: una sola vez,
     NO duplicado dentro del ColumnTransformer (primer intento lo tenía
     en dos sitios → colapsaría doble; corregido).
   - Paso 2 — ColumnTransformer con dos ramas:
     * Numéricas: SimpleImputer(median) + StandardScaler.
       Orden correcto: imputar ANTES de escalar (la mediana se calcula
       sobre datos aún sin transformar).
     * Categóricas: SimpleImputer(most_frequent) + OneHotEncoder(
       handle_unknown='ignore', sparse_output=False).
   - Paso 3 — LogisticRegression(max_iter=1500, class_weight='balanced').

2. DECISIONES DE DISEÑO Y SU JUSTIFICACIÓN:
   a) Herramienta One-Hot: se DESCARTA category_encoders; se usa el
      OneHotEncoder nativo de sklearn, mejor integrado con Pipeline/
      ColumnTransformer (cumple lo decidido el 10/11: garantía
      fit-train / transform-test).
   b) Dummies SIN StandardScaler: escalarlas 0/1 funciona pero rompe la
      interpretabilidad de coeficientes y amplifica varianzas de
      categorías casi exclusivas. Las numéricas SÍ se escalan
      (escals muy distintas + regularización L2 sensible a magnitudes).
      Decisión consciente, revisable en el GridSearchCV del paso 6.
   c) Imputador en rama categórica: salvavidas aunque la auditoría del
      07/11 no encontró nulos; no molesta si no actúa.
   d) class_weight='balanced' FIJADO a priori (excepción consciente
      documentada en el Plan de Modelado, no ajustada mirando
      resultados). Al comparar con árboles/ensembles, todos los modelos
      llevarán el mismo criterio para un concurso justo.
   e) random_state en LogisticRegression: IRRELEVANTE con los solvers
      por defecto (lbfgs es determinista); solo afecta a sag/saga.
      Se fijará si el grid llega a probar saga.
   f) max_iter=1500: preventivo contra convergence warnings.

3. DECISIÓN METODOLÓGICA — NO HAY SPLIT TRAIN/VALIDACIÓN APARTE:
   - La validación YA OCURRE DENTRO de cross_val_score/GridSearchCV
     (StratifiedKFold(5, shuffle=True, random_state=42)): cada fold de
     validación es un conjunto rotatorio nunca visto en su fold de
     entrenamiento. Añadir un split manual sería redundante.
   - El test sigue INTACTO hasta el paso 10 del plan (una sola vez).
   - Un split manual de validación solo tendría sentido con datasets
      enormes (CV cara) o calibración posterior; no aplica.

4. REGLA OPERATIVA registrada: la pipeline COMPLETA (colapso +
   preprocesado + modelo) es el estimador que pasa a cross_val_score:
   cada fold reajusta sus transformaciones → cero leakage. También los
   hiperparámetros de preprocesado serán buscables en el grid
   (prep__cat__imputer__strategy, etc.).

5. LECCIONES DE HIGIENE DE CÓDIGO (con errores cometidos y corregidos):
   - Pasos de Pipeline = tuplas separadas por comas, no diccionario
     con ':' (tres pipelines tenian ese error de sintaxis).
   - ColumnTransformer.transformers = LISTA de tuplas.
   - Alias de pasos según lo que hacen (un imputador no se llama
     'encoder'); alias mentiroso confunde al leerlo meses después.
   - PARÉNTESIS sin cerrar en LogisticRegression: Python no arranca;
     contar cierres de función/tupla/lista/Pipeline al final.

PENDIENTE PARA MAÑANA (20/11):
- VERIFICAR el mapa de colapsa_datos contra unique() reales
  ('No internet service' con espacios vs 'Nointernetsservice' sin
  espacios — posible desalineación con la limpieza del proyecto
  Clientes; la verificación nunique() post-fit decidirá).
- Función única de métricas reutilizable (pendiente desde el baseline
  naïve).
- Primera ejecución de la pipeline + cross_val_score (F1, folds comunes)
  y matriz de confusión.
- Registro en el LOG de la tabla comparativa (media ± std de F1).

Fecha: [20/11/2026]

MODELADO — PASOS 3-5: CENSO DE MODELOS Y VEREDICTO.

Fase base: defaults + class_weight='balanced' en todos; misma cv
(StratifiedKFold(5, shuffle=True, random_state=42)); mismos scorers;
pipeline completa (colapso+preprocesado+modelo) como estimador.

RESULTADOS (F1 media ± std | PR-AUC):
- Regresión logística: 0.632 ± 0.007 | 0.659  → GANADORA
- Random Forest:       0.599 ± 0.014 | 0.613
- Árbol sin podar:     0.487 ± 0.027 | 0.376

DECISIÓN (regla a priori): dif. F1 = 0.033 > tolerancia 0.01 y >
std de ambos → SIN empate técnico → no aplica parsimonia →
GANADORA: Regresión Logística. Pasará al GridSearchCV (paso 6).

PERFILES (matrices out-of-fold, train):
- Logística: ALARMISTA (recall 0.802 / precision 0.522; FN 296, FP 1099).
- RF: EQUILIBRADO (recall 0.640 / precision 0.564; FN 539, FP 739).
- Árbol: DÉBIL e inestable (~0.49/0.49).

LECTURAS:
1. Bagging confirmó su teoría: RF mató la varianza del árbol
   (std 0.027→0.014) y recuperó F1 (+0.112). No alcanzó a la logística.
2. Árbol sin podar + balanced = sobreajuste en crudo; su fracaso no
   condena a los árboles (la poda es tarea del grid).
3. GradientBoostingClassifier descartado del censo: no acepta
   class_weight → rompería el concurso justo. Candidato futuro vía
   sample_weight o HistGradientBoosting.
4. Logística gana a pesar de que el EDA apuntaba a árboles
   (no-linealidad, interacciones). Lección: el EDA orienta, el censo
   con defaults sentencia.

INCIDENTE DE SESIÓN — copypaste de métricas: se pegó el dict del árbol
como si fuera del RF; detectado porque matriz y dict no cuadraban
(recall de dict ≠ recall recalculado de matriz). Regla: ver SIEMPRE
dict + matriz del MISMO modelo y recalcular a mano una métrica como
verificación cruzada.

SIGUIENTE: paso 6 — GridSearchCV sobre la logística (pipeline completa
como estimator; grid: C, class_weight; hiperparámetros de preprocesado
buscables). Pendiente también: verificación del mapa de colapsa_datos
contra unique() reales.

Fecha: [20/11/2026]

MODELADO — PASOS 2-5 COMPLETADOS: VALIDACIÓN, CENSO DE MODELOS Y VEREDICTO.

1. PROTOCOLO DE EVALUACIÓN (montado y probado):
   - cross_validate con scoring=['f1', 'recall', 'precision',
     'average_precision', 'accuracy'] (strings de scorers de sklearn,
     NO funciones: scoring espera nombres registrados; error cometido
     pasando funciones y corregido).
   - cross_val_score solo admite UNA métrica; cross_validate una
     lista → herramienta correcta para la tabla comparativa.
   - cv = StratifiedKFold(5, shuffle=True, random_state=42), MISMA
     instancia reutilizada por todos los modelos (concurso justo).
   - Salida: 5 valores por métrica (uno por fold). Media y std se
     calculan a mano (round(4)); el máximo por fold sería
     cherry-picking → nunca.
   - best_score_ es de GridSearchCV (solo métrica de refit): no
     aplica en esta fase.

2. MATRIZ DE CONFUSIÓN OUT-OF-FOLD:
   - Herramienta: cross_val_predict(clasificador, X_train, y_train,
     cv=cv) → una predicción por fila, cada fila predicha por el
     modelo entrenado sin verla. Matriz global = suma de las 5 por
     fold, con enteros.
   - INCIDENTE DE LECTURA — matriz mal interpretada:
     * Reordené las celdas a mano asumiendo TP arriba-izquierda.
     * El layout nativo de sklearn es: filas = real, columnas =
       predicho; TN arriba-izquierda, TP abajo-derecha.
     * Consecuencia: leí los FP como FN ("muchos escapes,
       inaceptable") cuando la realidad era la inversa.
     * DETECCIÓN: verificación numérica — suma por filas. Fila
       real-1 = 1.495 (churners, 26.58%); si la "fila del TP" suma
       4.130, las etiquetas están mal asignadas. Cinco métricas
       independientes cuadrando con una sola asignación = lectura
       única posible.
   - LECCIÓN: no reordenar celdas manualmente; usar
     ConfusionMatrixDisplay.from_predictions y verificar sumas por
     fila contra y_train.value_counts().

3. DOCUMENTO CREADO: "Leer métricas y la matriz de confusión —
   Guía de bolsillo" (denominadores de cada métrica, mnemotecnia
   recall/precision, palanca del umbral, perfiles
   alarmista/selectivo/débil, ritual de lectura en 6 pasos).
   Conceptos fijados:
   - Recall mira a los REALES (¿cuántos positive cazo?); precision
     mira a mis ALERTAS (¿cuántas son ciertas?).
   - Precision/recall se INTERCAMBIAN a través del umbral; subir
     ambos requiere desplazar la curva PR (mejores features/modelo),
     no tocar el umbral.
   - Accuracy ≈ clase mayoritaria con desbalanceo: solo ilustrativa.

4. CENSO DE MODELOS (fase base: defaults + class_weight='balanced'
   en todos; misma cv; pipeline completa como estimador):

   RESULTADOS (F1 ± std | PR-AUC):
   - Regresión logística: 0.632 ± 0.007 | 0.659  → GANADORA
   - Random Forest:       0.599 ± 0.014 | 0.613
   - Árbol sin podar:     0.487 ± 0.027 | 0.376

   PERFILES (matrices out-of-fold, train, umbral 0.5):
   - Logística: ALARMISTA — TP 1199, FN 296 (escapa 20%),
     FP 1099, TN 3031. Recall 0.802 / Precision 0.522.
   - RF: EQUILIBRADO — TP 956, FN 539 (escapa 36%), FP 739,
     TN 3391. Recall 0.640 / Precision 0.564.
   - Árbol: DÉBIL — ~0.49/0.49, e inestable (std ~0.03).

5. VEREDICTO (regla a priori del plan):
   - Dif. F1 logística-RF = 0.033 > tolerancia 0.01 y > std de
     ambos → SIN empate técnico → no aplica parsimonia.
   - GANADORA DEL CENSO: Regresión Logística → pasa sola al
     GridSearchCV del paso 6.

6. LECTURAS DEL CENSO:
   - Bagging confirmó la teoría: RF mató la varianza del árbol
     solitario (std 0.027→0.014; F1 +0.112). No alcanzó a la
     logística.
   - Árbol sin podar + balanced = sobreajuste en crudo (memoriza
     cada fold). Su fracaso no condena a los árboles: la poda es
     tarea del grid, pero el RF queda fuera del paso 6 (grid SOLO
     para el ganador, según plan).
   - GradientBoostingClassifier descartado del censo: no acepta
     class_weight → rompería el concurso justo. Candidato futuro
     (sample_weight o HistGradientBoosting).
   - El EDA apuntaba a árboles (no-linealidad de tenure,
     interacciones); el censo dio la logística. LECCIÓN: el EDA
     orienta, el censo con defaults sentencia.
   - Predicciones falsables del marcador: "el ensemble ganará"
     (refutada), "el árbol empatará a la logística" (refutada),
     "el RF recupera pero no alcanza" (cumplida).

7. INCIDENTE DE SESIÓN — COPIPASTE DE MÉTRICAS:
   - Se pegó el dict del árbol como si fuera del RF; detectado
     porque dict y matriz no cuadraban (recall del dict 0.485 vs
     recall recalculado de la matriz 0.644).
   - REGLA: ver SIEMPRE dict + matriz del MISMO modelo y recalcular
     a mano una métrica desde la matriz como verificación cruzada.
   - Família de errores sin aviso de pandas/sklearn: la coherencia
     interna es la única defensa (mismo principio que el incidente
     del doble corr()).

8. DECISIÓN A PRIORI — FASE 2 CONDICIONAL (registrada antes del
   grid):
   - Si la logística afinada (paso 6) no alcanza un rendimiento
     "matemáticamente representativo", segunda fase: RandomForest
     con GridSearchCV (hiperparámetros tuneados), con test
     reservado nuevo si se activa.
   - PENDIENTE CRÍTICO: cuantificar "representativo". El criterio
     debe ser objetivo y escrito ANTES de ver resultados del grid
     (si es subjetivo, es puerta trasera al p-hacking).
   - Dificultad declarada: no se conoce el negocio real. Caminos
     considerados: (a) ratio FP:FN asumido como aproximación de la
     función de coste; (b) umbral F1-óptimo sobre CV como proxy
     neutro; (c) curva PR como simulador de escenarios antes de
     decidir. DECISIÓN APLAZADA: no bloquea el
     paso 6 (el scorer F1 ya está fijado a priori).

SIGUIENTE: paso 6 — GridSearchCV sobre la logística (pipeline
completa como estimator; grid: C, class_weight=[None,'balanced'];
hiperparámetros de preprocesado buscables vía prep__...). Después:
paso 7 (curvas ROC/PR out-of-fold) y decisión de umbral (paso 8).
Pendiente también: verificar el mapa de colapsa_datos contra
unique() reales antes de ejecutar.

Fecha: [23/11/2026]

DECISIÓN METODOLÓGICA — MUTUAL INFORMATION (punto 6 opcional del plan
de EDA, activado por necesidad del modelado).

1. CONTEXTO: el paso 2.3 (ranking Pearson) documentó limitaciones para
   relaciones no lineales/monotónicas (tenure: curvatura exponencial,
   hallazgo #1; monthlycharges: no monotónico por segmentos, hallazgo
   #4). El debate de variantes polinomiales para la logística del paso 6
   reveló la necesidad de un contraste no paramétrico antes de decidir.

2. JUSTIFICACIÓN DEL RETRASO: el MI no se ejecutó durante el EDA porque
   su motivación (avalar o descartar términos no lineales en la
   regresión) no existía aún. Es trabajo iterativo: el modelado formula
   la pregunta, la herramienta del EDA la responde. Anotado como
   decisión consciente, no como omisión.

3. UBICACIÓN: se ejecuta en el NOTEBOOK DEL EDA (pertenece a esa fase),
   con exportación de conclusiones a este LOG.

4. DISEÑO DEL CONTRASTE:
   - mutual_info_classif con random_state=42 (estimación estocástica
     por vecinos).
   - Comparación de rankings: MI vs |r| de Pearson (paso 2.3).
   - HIPÓTESIS FALSABLES a priori (del plan):
     a) monthlycharges escala puestos en MI vs Pearson (infra-
        ponderación por no-monotonía) → avala V2 (interacción
        internetservice × monthlycharges).
     b) tenure también mejora en MI (curvatura) → avala V1 (término
        no lineal de tenure).
     c) contract, internetservice arriba en ambos → robustez, sin
        acción nueva.
   - Posible hallazgo genuinamente nuevo: variable con |r|≈0 pero MI
     alta (relación no monotónica invisible a Pearson).

5. DESTINO DEL RESULTADO: decidir qué variantes entran en el grid del
   paso 6 (V0 referencia; V1 tenure no lineal; V2 interacciones;
   V3 ambas). Variables avaladas por MI entran; no avaladas, se
   descartan con evidencia documentada.

   Recordatorio: decisión de umbral de negocio (fase 2 condicional,
   criterio "representativo") sigue pendiente "a frescas".

   CONTRASTE MI (paso 6 del plan EDA, ejecutado en notebook EDA):
- Setup: X dummificado (38 col), numéricas escaladas, discrete_features
  por prefijo (35 discretas: 34 dummies + seniorcitizen), rs=42.
- Ranking MI top: contract_Monthtomonth 0.0951 >> tenure 0.0629 >
  contract_Twoyear 0.0602 > internetservice_Fiberoptic 0.0473 >
  monthlycharges 0.0465 > totalcharges 0.0450 > e-check 0.0449.
- Hipótesis a priori: (a) monthlycharges sube 8º→5º y adelanta a
  totalcharges → CONFIRMADA (no-monotonía, avala V2). (b) tenure se
  mantiene 2º sin escalar → aval débil para V1 (se prueba con
  expectativa moderada). (c) top robusto en ambas métricas ✓.
  (d) sin relaciones |r|≈0/MI alta; e-check cae 4º→7º (eco del bloque
  colineal); cola muerta confirmada en ambos (gender ~0.00002).
- SENTENCIA: grid con V0 (referencia), V1 (tenure, expectativa
  moderada), V2 (interacciones, avalada). C y class_weight
  [None,'balanced'] acompañan. Gender/phoneservice: descarte
  reforzado.

  Fecha: [24/11/2026]

MODELADO — PASO 6: GRIDSEARCHCV EJECUTADO Y VEREDICTO.

1. SETUP: 40 combinaciones (2 tenures × 2 interacciones × 5 C × 2
   class_weight) × 5 folds = 200 entrenamientos. Misma cv del censo
   (K=5, shuffle, rs=42). scoring='f1'. return_train_score=True.

2. RESULTADOS CLAVE (mean_test_score ± std):
   - Rank 1: V2 (interacciones) + C=0.01 + balanced → 0.6351 ± 0.0107
   - Rank 2: V3 (ambas) + C=0.01 + balanced → 0.6348 ± 0.0107
   - Rank 4: V0 (todo passthrough) + C=1 + balanced → 0.6329 (config
     exacta del censo: 0.6322 — reproduce el censo ✓, sanity check)
   - C=0.01 domina el top-10 (regularización fuerte).
   - Sin sobreajuste: brecha train-CV ~0.004 en todas.

3. VEREDICTO (regla a priori del plan):
   - V2 vs V0 = +0.0022 < tolerancia 0.01 y < std → EMPATE TÉCNICO
     (de hecho, todo el top-10 dentro de 0.004).
   - Parsimonia → GANA V0: la logística ORIGINAL del censo retiene
     el cetro. Las variantes V1/V2/V3 se descartan con evidencia
     documentada.

4. LECTURAS:
   a) MI acertó el ranking (V2 1ª, V3 2ª) pero el aporte neto
      (+0.002) es ruido. LECCIÓN: aval de ranking ≠ aporte
      predictivo bajo regularización fuerte; el EDA orienta, la
      tolerancia decide.
   b) C=0.01 aplasta los coeficientes nuevos → las features extra
      quedan insignificantes. Coherente con el techo de PR-AUC
      (~0.65-0.70) discutido: la señal lineal ya captura lo
      esencial.
   c) class_weight='balanced' gana en TODO el top-10 (ningún None)
      → decisión del 19/11 CONFIRMADA por CV; deja de ser
      provisional.
   d) Sanity check valioso: V0 con C=1 reproduce el censo
      (0.6329 vs 0.6322) → el grid es consistente con el censo.

5. FASE 2 CONDICIONAL: NO se activa por defecto del afinado (el
   grid confirma que la logística está en su techo). La cuestión
   "¿el techo es suficiente?" remite a la decisión de negocio
   "a frescas" (pendiente), que condicionará el umbral (paso 8) y
   la posible activación de la fase 2 (RF tuneado).

SIGUIENTE: paso 7 — curvas PR (y ROC) out-of-fold del modelo final
(V0, C=1, balanced) con cross_val_predict(method='predict_proba');
luego decisión de negocio y paso 8 (umbral).

Fecha: [25/11/2026]

MODELADO — PASO 7: CURVAS PR Y ROC OUT-OF-FOLD + LECTURA GENERAL
DE CURVAS.

1. GENERACIÓN DE LAS CURVAS:
   - cross_val_predict(clasificador, X_train, y_train, cv=cv,
     method='predict_proba')[:, 1] → probabilidades OUT-OF-FOLD
     (una por fila de train, cada fila predicha por el modelo que no
     la vio). Misma cv del censo/grid (K=5, shuffle, rs=42).
   - precision_recall_curve y roc_curve de sklearn sobre esas
     probabilidades.Detalle de API: el array de umbrales tiene UN
     elemento menos que precision/recall (último punto sin umbral).
   - MODELO UTILIZADO: clasificador (V0, C=1, balanced) — decisión
     por parsimonia tras el empate técnico del grid. NOTA: el
     "modelo final" no es grid.best_estimator_ por definición, sino
     el ganador tras la jerarquía completa (F1 → empate →
     parsimonia); hoy coinciden, pero conceptualmente son cosas
     distintas. Sanity check: best_params_ = C=1, balanced, ambos
     pasos passthrough → coincide con clasificador ✓.
   - Test sigue INTACTO (paso 10, una sola vez).

2. FIGURA Y TRAMPA DE LECTURA DETECTADA:
   - Figura: PR (azul) y ROC (naranja) superpuestas. AMBAS SANAS:
     ROC muy por encima de la diagonal; PR por encima de la
     prevalencia (0.266), muriendo en recall=1 con precision≈0.28.
   - INCIDENTE EVITADO: se interpretó el CRUCE de las dos curvas
     (≈recall 0.22, valor 0.77) como umbral óptimo "0.76-0.77".
     FALSO: las curvas viven en espacios distintos (precision vs
     recall / TPR vs FPR); su cruce es artefacto geométrico sin
     significado. Además, los umbrales NO se ven en la curva: son
     un parámetro oculto que recorre la línea; solo el array
     'umbrales' los recupera.
   - Verificación pendiente: F1 en recall 0.22/precision 0.77 daría
     ≈0.34 (peor que el 0.632 del punto 0.5) → el cruce no puede ser
     el óptimo de F1. El F1-óptimo esperado cae cerca del umbral
     0.5 (zona recall 0.7-0.8).

3. TEORÍA DE CURVAS — APUNTES CONSOLIDADOS:
   - ROC: TPR vs FPR por umbral. Referencias: (0,0), (1,1),
     diagonal = azar; ideal = esquina sup-izq. Ejes normalizados
     POR CLASE → estable ante desbalanceo (virtud = ceguera: puede
     verse bonita con precision desastrosa). AUC = P(churner reciba
     mayor probabilidad que un no-churner en pareja aleatoria).
   - PR: precision vs recall por umbral. Referencias: arranca
     arriba-izq, muere en (recall=1, precision=prevalencia); suelo
     del azar = horizontal en la prevalencia. Los FP pesan
     directamente en el eje Y → la visión honesta con desbalanceo
     (por eso es la decisoria en este proyecto). Punto ciego:
     ignora los TN.
   - Lectura transaccional de la PR: se recorre hacia la derecha
     COMPRANDO recall y pagando precision. El "hombro" = cambio de
     régimen (antes: recall barato; después: caro).
   - Cuatro diferencias clave: geometría opuesta; referencia del
     azar distinta; sensibilidad al desbalanceo opuesta; lo que
     cada una ve (ROC: ambas clases por tasas; PR: solo mecánica de
     alertas).

4. FAMILIAS DE CURVAS (aclaración conceptual — dos ejes distintos):
   - Curvas de EVALUACIÓN (ROC/PR): recorren el eje del UMBRAL;
     muestran el menú de operating points del modelo ya entrenado.
     NO muestran "cómo aprende" ni "cómo mejorar".
   - Curvas de DIAGNÓSTICO (learning/validation curve): recorren
     tamaño de train / un hiperparámetro; orientan DÓNDE cabría
     mejora (más datos, mejor valor del parámetro).
   - Conexión: el barrido de C del grid ES una validation curve en
     forma tabular → ya diagnosticó meseta (C=0.01 apenas mueve el
     F1, todo empatado). Predicción falsable registrada: una
     learning curve mostraría curvas bastante convergidas (techo de
     señal).
   - Funciones de ayuda propias (plot_validation_curve /
     plot_learning_curve) revisadas: BUG conceptual detectado (el
     '-' presupone scorers neg_* de sklearn; con 'f1' positivo
     invertiría las curvas en silencio) → resolver con parámetro
     explícito o contrato documentado. Inconsistencia menor: una
     devuelve ax, la otra plt → unificar a ax. Guardadas para la
     futura clase de ayuda (post-proyecto).

5. QUÉ CERTIFICAN DOS CURVAS SANAS (y qué no):
   - SÍ: hay señal real (superado el azar); el RANKING de
     probabilidades es correcto (propiedad que explotan todos los
     umbrales); existe compromiso recall/precision negociable
     (hay menú); coherencia interna de dos técnicas independientes.
   - NO: que el modelo sea excelente en absoluto (PR-AUC 0.659 con
     techo ~0.65-0.70 = sanos y CERCA DEL TECHO); qué operating
     point elegir (la curva es el menú, no el critico); rendimiento
     en test; calibración de probabilidades (paso 7.5 opcional).
   - Síntesis: "fundamento sólido, adelante con la decisión fina".

6. ESTADO DEL PUNTO ACTUAL (umbral 0.5, para los apuntes):
   - Foto puntual vs película: todas las métricas del censo/grid
     son el FOTOGRAMA del umbral 0.5; las curvas, la PELÍCULA
     completa. Coherencia verificada: (0.802, 0.522) cae sobre la
     curva PR dibujada.
   - Diagnóstico del punto: perfil ALARMISTA (huella de
     class_weight='balanced': recall 0.802 pagando precision 0.522),
     justificado por la función de coste del LOG 01/11 (FN > FP).
   - Conexión conceptual: el umbral 0.5 es la última decisión
     "gratuita" del pipeline (default de sklearn, no decisión
     tomada). El paso 8 existe para convertirlo en decisión
     documentada.

SIGUIENTE (paso 8):
- Cálculo numérico del F1 por umbral (f1_score(y_train,
  y_proba_cv >= u) para cada u del array; argmax) → F1-óptimo como
  proxy neutro. Esperado cerca de 0.5 según la geometría (ver §2).
- DECISIÓN DE NEGOCIO "a frescas": ratio FP:FN asumido, o recall
  mínimo, o F1-óptimo como plan A. La curva PR es el menú con
  precios; el criterio lo fija el negocio.
- Marcas sobre la figura: punto 0.5 (actual), F1-óptimo, escenarios
  de negocio (0.6, 0.65, 0.7) con su pareja precision/recall.
- Después: paso 9 (reevaluación con el nuevo umbral sobre las
  MISMAS curvas) y paso 10 (test UNA vez).

  # LOG — 26/11/2026

## MODELADO — PASO 8: BÚSQUEDA DEL UMBRAL ÓPTIMO + INCIDENTE DE ARRAY CONTAMINADO

### 1. RECUPERACIÓN CONCEPTUAL (aprendido antes de ejecutar)

- **Predicciones out-of-fold**: cada fila del train predicha por un clon de la
  pipeline que NO la vio durante su ajuste. `cross_val_predict` no reutiliza
  el modelo entrenado: clona la pipeline 5 veces (clones frescos), entrena
  cada clon sin un fold distinto y concatena. Misma receta, distinta
  exposición a los datos.
- **random_state del skf**: garantiza reproducibilidad de los folds (mismo
  reparto en cada ejecución), NO que el modelo "repita" vistas.
- **El umbral no es un hiperparámetro**: no se selecciona con validation_curve
  ni GridSearchCV; es una decisión POSTERIOR al entrenamiento. Las funciones
  plot_validation_curve / plot_learning_curve no aplican aquí; el barrido
  manual de F1 por umbral es el enfoque correcto.
- **Dos figuras separadas (menú vs crítica)**:
  * Curva PR (paso 7): ejes recall vs precision → el MENÚ de operating points.
  * Curva umbral-vs-F1 (paso 8): ejes umbral vs F1 → el CRITIC que señala
    qué punto pedir. No se superponen jamás; la conexión es puntual (el
    operating point elegido se MARCA sobre la PR en el paso 9).
- **Array de umbrales**: se usó el de precision_recall_curve (no una rejilla
  linspace) para que cada F1 corresponda a un punto real de la curva PR.
  Recordatorio API: tiene UN elemento menos que precision/recall.

### 2. PROCEDIMIENTO DEL BARRIDO

```
f1s = [f1_score(y_train, y_proba_cv >= u) for u in umbrales]
mejor_i  = np.argmax(f1s)      # POSICIÓN (entero), no el valor
mejor_f1 = f1s[mejor_i]        # el VALOR del máximo
```

- TRAMPA EVITADA (casi): `np.argmax` devuelve un índice; llamar a esa
  variable `mejor_f1` hace que el nombre mienta (familia del alias
  mentiroso). La banda de meseta se define con el VALOR: f1 ≥ mejor_f1 − 0.005.
- Elección dentro de la meseta: mismo principio que la regla de empate
  técnico del censo → dentro de la banda todos empatan; el centro de la
  banda es la elección neutral (no privilegia picos puntuales del argmax).
- Verificación de contigüidad de la banda: np.diff sobre los umbrales en
  banda; si el mayor hueco es del orden de la separación típica, es un
  bloque compacto y min/max/centro son fiables.

### 3. INCIDENTE GRAVE — ARRAY CONTAMINADO (detección por verificación cruzada)

- **Síntoma**: con umbral 0.5, las cifras daban recall 0.546 / precision
  0.652 / F1 0.594, cuando el censo del 20/11 registró 0.802/0.522/~0.632.
  Además, al bajar el umbral el recall BAJÓ (0.546→0.758 imposible... no:
  al rehacerlo todo cuadró; el primer conjunto de cifras mezclaba arrays).
- **Causa raíz**: la celda del GridSearchCV REESCRIBE la variable
  `clasificador` con la pipeline del grid, cuyo LogisticRegression NO lleva
  class_weight='balanced' (el balanced lo busca el param_grid). Al reejecutar
  el notebook, la variable del modelo final quedó pisada por la del grid →
  cross_val_predict calculó probabilidades de la logística SIN balanced
  (perfil selectivo, coherente con esa firma).
- **Detección**: la propiedad de monotonia (bajar umbral ⇒ recall solo puede
  subir) + el sanity check del 0.5 contra cifras registradas del censo.
- **Corrección**: reejecutar la celda del modelo final (V0, C=1, balanced)
  para restaurar la variable. NO editar la pipeline del grid (su falta de
  class_weight es intencional: lo explora el param_grid; añadirlo sería
  doble especificación).
- **Acción preventiva adoptada**: renombrar la pipeline del grid a
  `pipe_grid` para eliminar el pisote de nombres.
- **LECCIÓN**: reejecutar un notebook de arriba a abajo puede sobrescribir
  variables de decisión con variantes de experimentos; las celdas
  "históricas" no son inofensivas. Defensas: (1) nombres únicos por objeto,
  (2) sanity check contra cifras registradas (el 0.802 del censo detectó
  todo), (3) guardar el array canónico con np.save para fijar procedencia.
  Es el incidente del "copypaste de métricas" (20/11) elevado a "celda
  histórica que dispara".

### 4. RESULTADOS DEL PASO 8 (array canónico: V0, C=1, balanced, skf habitual)

- Sanity check del 0.5: recall 0.8027 / precision 0.5224 / F1 0.6329 →
  reproduce el censo ✓ (array validado).
- Barrido: 5613 umbrales (= nº de probabilidades distintas), f1s alineado.
- Pico: argmax en zona ~0.5 (coherente con la geometría prevista el 27/11;
  la refutación anterior del ~0.31 pertenecía al array contaminado).
- Meseta (tolerancia 0.005): banda [0.498, 0.597], contigua (max hueco
  0.0017), ~280 umbrales. Centro ≈ 0.55 (redondeado por operatividad).
- HALLAZGO CLAVE: el umbral 0.5 cae DENTRO de la meseta → el default de
  sklearn ya era prácticamente F1-óptimo (empate técnico en toda la banda).
- Pareja del 0.55: recall 0.7632 / precision 0.5410 / F1 0.6319.
- Pareja del 0.50: recall 0.8027 / precision 0.5224 / F1 0.6329.
- Lectura: subir 0.5→0.55 compra precision (+0.019) pagando recall (−0.040)
  con F1 idéntico → decisión por función de coste, no por F1.

### 5. DECISIÓN DE NEGOCIO "A FRESCAS" (pendiente desde el 20/11 — MARCO RESUELTO)

- Matiz introducido hoy sobre el criterio del 01/11 (FN > FP): el FP TAMBIÉN
  tiene coste real (campañas de retención sobre clientes que no se iban =
  gasto sin retorno y posible fatiga del cliente).
- Marco resultante: FN sigue siendo el error más caro, pero el FP pesa lo
  suficiente como para NO maximizar recall a toda costa → criterio de
  EQUILIBRIO, para lo cual el F1 es el proxy neutro adecuado.
- CADENA CAUSAL documentada: (1) función de coste 01/11 + matiz de hoy →
  (2) criterio de equilibrio → (3) F1 como proxy del equilibrio →
  (4) umbral = centro de la meseta. Cada eslabón justifica el siguiente;
  el criterio se escribió antes de ver la pareja final (anti p-hacking).
- DECISIÓN ABIERTA entre: 0.5 (más recall, coherente con FN>FP), 0.55
  (menos FP, coherente con el coste de campaña), u otro punto de la banda
  [0.498, 0.597]. A resolver al abrir la jornada.

### 6. PREDICCIONES FALSABLES — BALANCE DE HOY

- "El F1-óptimo cae cerca de 0.5" (27/11): CUMPLIDA con el array canónico;
  la refutación aparente del ~0.31 era síntoma del array contaminado.
- Lección: una refutación sorprendente puede ser señal de contaminación del
  experimento, no de falsedad de la hipótesis. Verificar procedencia antes
  de reescribir la teoría.

 ### 7. NUEVA REGLA OPERATIVA — PERSISTENCIA DE HITOS (nacida del incidente)
Regla: todo hito confirmado (ganador del censo, modelo afinado del grid, umbral elegido, array de probabilidades canónico) se persiste EN EL MOMENTO de su confirmación, no al final del proyecto.
Herramientas: joblib.dump para pipelines/modelos; np.save para arrays. Cada artefacto con su sanity check de carga (cargar y verificar contra la cifra registrada del hito).
Práctica inmediata: crear directorio modelos/ en el proyecto y guardar ahí el modelo final confirmado + y_proba_cv canónico.
Proyección futura: par de funciones guarda_hito()/carga_hito() con verificación integrada, candidatas a la clase de ayuda post-proyecto.

### 8 (CIERRE): UMBRAL FINAL 0.5 + REPRODUCCIÓN + PERSISTENCIA

# LOG 30/11/2026

Banda de meseta F1: [0.498, 0.597], centro ≈0.55.

DECISIÓN: se mantiene el umbral 0.5.

Justificación: 

- La meseta es plana, no hay señal estadística que prefiera 0.55 (+0.0009 de F1, dentro del ruido de CV).
- Criterio de coste: bajar el umbral compra ~15 TP adicionales por punto de recall a cambio de ~26 FP por punto--> La relación de intercambio no compensada para este negocio (FN más caro, pero FP pesa).

Registro: es una decisión de coste sobre una meseta estadísticamente plana, no una omisión de optimización.

- Punto operativo sobre las curvas:

Curvas PR/ROC out-of-fold regeneradas desde y_proba_cv canónico, con punto operativo (umbral 0.5) proyectado sobre ambas curvas vía argmin(|umbrales - umbral|).
Lectura PR: punto en recall ≈0.80 / precision ≈0.52, muy por encima del azar (prevalencia 0.266). Lectura ROC: TPR ≈0.80 / FPR ≈0.25.
Matriz de confusión out-of-fold en 0.5 (coincide con la del concurso de modelos, canon confirmado): TP 1200 / FN 295 / FP 1097 / TN 3031.
Persistencia (regla LOG §7)
modelos/pipe_v0.joblib: pipeline completa (colapso → V0 passthrough → preprocesamiento → LogisticRegression(C=1, class_weight='balanced', max_iter=1500)), entrenada con todo X_train.
modelos/umbral.json: {"umbral": 0.5, "justificacion": "meseta plana + criterio de coste", "f1_cv": 0.6329}.
modelos/y_proba_cv.npy: probabilidades out-of-fold canónicas.
Sanity check de carga incluido (cargar joblib + predecir + comprobar formas).
Celda de carga al inicio del notebook como arranque estándar de jornadas.
Estado.

PASO 8: CERRADO. Siguiente: paso 9 (reevaluación en 0.5: informe del operating point — métricas + matriz + coste por FP), luego paso 10 (test UNA sola vez).

### SIGUIENTE (paso 9 y 10):
- Guardar y_proba_cv canónico con np.save (procedencia fija).
- Paso 10: test UNA sola vez (regla dura). Después: joblib + LOG final +
  commit/GitHub.

Fecha: 01/12/2026

### 9: Reevaluación con el umbral
Umbral final: 0.5, mantenido por decisión de coste sobre banda de meseta plana ([0.498, 0.597], F1 en 0.55 = 0.6319 < 0.6329 en 0.5; ganancia no representativa y relación TP/FP desfavorable: ~15 TP ganados por ~26 FP pagados por punto de umbral).
Informe del operating point generado en paso 8: métricas canónicas CV (recall 0.8027, precision 0.5224, F1 0.6329) y matriz out-of-fold (TP 1200 / FN 295 / FP 1097 / TN 3031).
Curvas PR/ROC regeneradas desde y_proba_cv canónico con punto operativo proyectado (argmin(|umbrales - umbral|)).
Decisión documentada como razonada por coste empresarial de campañas inútiles, no por omisión de optimización.

### Paso 10: Evaluación final en test — UNA SOLA VEZ (regla dura cumplida)
Fabricación del modelo final (corrección de orden respecto al plan):

fit(X_train, y_train) — entrenamiento final con todo el train (los clones de CV no entrenan la variable original; incidente documentado: dump ejecutado antes del fit → re-dump tras el fit completo, sanity check repetido).
Persistencia: Modelos/pipe_v0.joblib (pipeline completa: colapso → V0 passthrough → preprocesamiento → LogisticRegression(C=1, class_weight='balanced', max_iter=1500)), Modelos/umbral.json (umbral 0.5 + F1 CV + justificación), Modelos/y_proba_cv.npy (probabilidades out-of-fold canónicas).
Sanity check de carga en variable nueva: predice ✓, estructura íntegra ✓, canon de hiperparámetros ✓.
Celda única del test (autosuficiente: carga modelo + parquets + JSON, asertos de longitud y tipo, firma de prevalencia 0.2658, predict_proba → binarización a 0.5 → métricas → matriz). Ejecutada UNA vez. Resultado oficial:

Métricas en test:

F1: 0.6098
Recall: 0.8021
Precision: 0.4918
Accuracy: 0.7271
Matriz de confusión: TP 300 / FN 74 / FP 310 / TN 723
Comparación CV vs test:

Recall: 0.8027 → 0.8021 (clavado, −0.0006)
Precision: 0.5224 → 0.4918 (−0.031)
F1: 0.6329 → 0.6098 (−0.023)
Interpretación: recall idéntico indica que el ordenamiento por riesgo generaliza; la caída moderada de precision es comportamiento típico del fit final, dentro de la variabilidad de folds del censo. Sin desplomes: sin señales de overfitting del tuning, leakage ni corrupción de procedencia.

Notas de rigor:

El "PR-AUC" (0.448) de calcula_metricas computado sobre predicciones binarias no es un PR-AUC comparable; documentado para no inducir a error en futuras lecturas.
El test no abre negociaciones: ninguna decisión posterior se basa en reoptimizar sobre test.
Cierre del proyecto
Flujo completo ejecutado con procedencia verificable: EDA (01/11) → auditoría → correlaciones/MI → baseline naïve → concurso de modelos (logística ganadora) → GridSearchCV (V0 por parsimonia ante empate) → umbral (0.5, meseta plana + coste) → test único. Pendientes de repo: corregir comentario obsoleto # con 0.31 (celda [112]), decide .gitignore para Modelos/ (binarios joblib/npy), commit y push.


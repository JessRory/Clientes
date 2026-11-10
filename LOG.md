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

PLAN PARA MODELADO (acordado, a desarrollar):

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

PLAN PARA MODELADO (acordado, a desarrollar):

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

ESTADO: EDA cuantitativo COMPLETO (auditoría tabular + EDA visual +
correlaciones + desambiguación). Siguiente jornada: releer EDA,
apuesta previa sobre qué familia ganará, y primer modelado.

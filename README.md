Clientes — Predicción de Abandono (Churn)
Proyecto de Ciencia de Datos de extremo a extremo: análisis estadístico, EDA y modelado de un dataset tipo Telco (IBM) para predecir la_cancelación de clientes (churn).

Resultado final en test: F1 0.6098 · Recall 0.8021 · Precision 0.4918

Objetivo:
Predecir qué clientes abandonarán la compañía priorizando el recall (detectar al máximo de abandonos reales) sin disparar los falsos positivos (campañas de retención mal dirigidas tienen coste). El desbalanceo del dataset (~2.77:1) exige métricas sensibles a la clase minoritaria.

Estructura
Clientes/<br>
├── Datos/<br>
│   └── Raw/              # Dataset original (IBM Telco), intacto<br>
│   └── Processed/        # Datos procesados tras el EDA<br>
├── Modelos/              # Artefactos del hito final<br>
│   ├── pipe_v0.joblib    # Pipeline completa entrenada<br>
│   ├── umbral.json       # Umbral de decisión + justificación<br>
│   └── y_proba_cv.npy    # Probabilidades out-of-fold canónicas<br>
├── notebooks/            # Carga,EDA y modelado<br>
├── LOG.md                # Registro cronológico de decisiones e incidentes<br>
└── README.md<br>

Metodología:
EDA visual y estadístico (05/11–11/11): distribuciones, correlaciones (ranking por |r| con dummies), MI, cruces del target. Hallazgo central: perfil "cliente nuevo + contrato mes a mes + fibra óptica".
Concurso de modelos (comparación justa): regresión logística, árbol de decisión y Random Forest bajo la misma partición StratifiedKFold(5, shuffle, rs=42) y mismos hiperparámetros por defecto. Ganó la regresión logística (F1 0.632 ± 0.007).
GridSearchCV del ganador: variantes de features V0–V3 × regularización. Empate V2 vs V0 (<0.01) → parsimonia gana: V0 original con C=1.
Umbral de decisión: banda de meseta de F1 [0.498, 0.597] evaluada sobre y_proba_cv (cross_val_predict). Se mantiene 0.5 por criterio de coste de negocio.
Test una sola vez: evaluación final única sobre X_test con procedencia completa (parquet, split original rs=42, stratify).
Modelo final
Pipeline de scikit-learn: colapso de niveles redundantes → passthrough (V0) → imputación + escalado (numéricas) / imputación + One-Hot (categóricas) → LogisticRegression(C=1, class_weight='balanced', max_iter=1500).

Reglas del proyecto:
El test se evalúa una sola vez, al final; sus números no se renegocian.
Toda decisión se justifica en el LOG antes de implementarse.
Procedencia: los hitos se persisten (joblib/JSON/npy) y se verifican con sanity checks.
Los datos crudos nunca se modifican.
Herramientas
Python 3.13 · uv · pandas · numpy · scikit-learn · matplotlib/seaborn · joblib. Análisis estadístico reutilizable en AnalisisEstadistico (ajusta el enlace si el owner es otro).

Licencia
MIT
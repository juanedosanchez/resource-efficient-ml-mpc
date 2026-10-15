# ML + MPC + FPGA para decisiones financieras

> **Línea de investigación:** integración de aprendizaje automático de baja complejidad, control predictivo y aceleración parcial en FPGA para evaluar decisiones financieras bajo costos de transacción y restricciones de riesgo, latencia y recursos de hardware.

**Estado:** planificación e implementación inicial  
**Duración objetivo:** 18 semanas  
**Enfoque:** investigación reproducible; no es un sistema de trading listo para producción ni una recomendación de inversión.

---

## 1. Pregunta de investigación

**¿En qué medida la integración de un modelo de aprendizaje automático de baja complejidad con un controlador predictivo, cuya inferencia se acelera parcialmente mediante FPGA, mejora el desempeño financiero neto de costos de transacción frente a estrategias de referencia, bajo restricciones de riesgo, latencia y recursos de hardware?**

La investigación no presupone que la integración vaya a mejorar la rentabilidad. Busca medir **cuándo, cuánto y bajo qué condiciones** aporta valor, y cuándo los costos, el ruido de mercado o las limitaciones de hardware eliminan cualquier ventaja.

## 2. Objetivo general

Diseñar y evaluar experimentalmente un sistema de decisión financiera que combine predicción mediante *machine learning* (ML) y control predictivo basado en modelos (MPC), y determinar si acelerar parcialmente la inferencia mediante FPGA ofrece ventajas medibles sin comprometer la calidad de las decisiones ni las restricciones de implementación.

### Objetivos específicos

1. Preparar y auditar datos financieros con información temporal y variables de microestructura.
2. Entrenar y evaluar modelos predictivos de baja complejidad frente a referencias sencillas.
3. Diseñar un controlador MPC que incorpore señal predictiva, costos de transacción y restricciones de riesgo/posición.
4. Implementar una parte acotada de la inferencia en FPGA y contrastarla con una referencia de software.
5. Evaluar desempeño financiero neto, riesgo, latencia, uso de recursos y, si es posible medirlo de forma fiable, consumo energético.
6. Documentar resultados positivos y negativos con experimentos reproducibles.

## 3. Alcance inicial

Para mantener el proyecto viable:

- Empezar con **un mercado o conjunto de datos, una variable objetivo, un modelo pequeño y un controlador**.
- Desarrollar primero una simulación reproducible en software.
- Implementar en FPGA una operación concreta, inicialmente la inferencia del modelo o una parte del procesamiento de características.
- Mantener el solver MPC en CPU en la primera versión.
- No asumir que el modelo completo ni el solver cabrán en la FPGA: comprobar recursos mediante síntesis.
- No asumir que una mejor predicción produce automáticamente una estrategia rentable.
- No ejecutar operaciones financieras reales como parte de la validación inicial.

### Decisión de alcance pendiente

El plan actual favorece un problema de **libro de órdenes y control de posición/inventario a horizonte corto**. Esto es distinto de la optimización de portafolios con rebalanceo horario o diario. Confirmar el mercado, horizonte, disponibilidad de datos y modelo de ejecución antes de cerrar el protocolo experimental.

## 4. Arquitectura propuesta

```text
Datos de mercado / libro de órdenes
              |
              v
Limpieza, validación temporal y características
              |
              v
Modelo ML de baja complejidad
(probabilidad o estimación de movimiento del precio)
              |
              v
Controlador MPC
(posición, inventario, riesgo y costos)
              |
              v
Simulador de ejecución y backtesting
              |
              +-----------------------------+
              |                             |
              v                             v
Métricas financieras                  Métricas de sistema
retorno neto, riesgo,                 latencia, recursos,
turnover, drawdown                    energía si es medible
                                            ^
                                            |
                              Inferencia parcial en FPGA
                              comparada con referencia CPU
```

## 5. Subproyectos

| ID | Subproyecto | Ventana objetivo | Entregable principal | Criterio de salida |
|---|---|---|---|---|
| P1 | Datos y microestructura financiera | Semanas 1–3 | Dataset procesado, diccionario de variables y análisis exploratorio | Datos auditados y pipeline reproducible, sin uso de información futura |
| P2 | Predicción con ML | Semanas 3–6 | Pipeline de entrenamiento, modelo guardado y reporte | Evaluación cronológica fuera de muestra y comparación con referencias |
| P3 | Control predictivo financiero | Semanas 5–9 | Formulación MPC, simulador y análisis de sensibilidad | Restricciones verificadas y comparación justa con políticas de referencia |
| P4 | Inferencia FPGA | Semanas 9–13 | Módulo RTL, testbench y reporte de síntesis | Salidas contrastadas con software; latencia y recursos medidos |
| P5 | Backtesting y robustez | Semanas 7–15 | Motor de evaluación y reporte | Costos y riesgo incluidos; resultados robustos a escenarios y períodos |
| P6 | Integración y benchmark | Semanas 14–18 | Demo modular, benchmark e informe final | Comparación reproducible que responde la pregunta central |

Las ventanas pueden solaparse. El backtesting básico comienza pronto; P4 puede avanzar una vez que la interfaz del modelo esté estable.

### P1. Datos y microestructura

**Pregunta:** ¿Qué características del mercado contienen información útil para anticipar movimientos del precio medio?

Tareas:
- Seleccionar una fuente de datos y comprobar acceso, licencia, cobertura y granularidad.
- Auditar timestamps, datos faltantes, duplicados y consistencia.
- Explorar spread, profundidad y desequilibrio de órdenes (*order flow imbalance*) cuando los campos disponibles lo permitan.
- Definir qué información estaría disponible en cada instante.

Entregables:
- Notebook de exploración.
- Pipeline reproducible.
- Diccionario de datos y variables.
- Nota sobre limitaciones y sesgos.

### P2. Modelo predictivo de baja complejidad

**Pregunta:** ¿Un modelo sencillo anticipa movimientos del precio medio de forma consistente fuera de muestra?

Tareas:
- Definir variable objetivo y horizonte de predicción.
- Crear una referencia ingenua y una regla sencilla.
- Probar regresión logística; evaluar un XGBoost pequeño como alternativa.
- Separar entrenamiento, validación y prueba cronológicamente.
- Registrar calidad predictiva, complejidad y tiempo de inferencia.

Entregables:
- Pipeline de entrenamiento.
- Modelo serializado y definición de entradas/salidas.
- Reporte de métricas y análisis de errores.

### P3. Controlador MPC

**Pregunta:** ¿El MPC convierte una señal predictiva imperfecta en mejores decisiones después de considerar costos y riesgo?

Tareas:
- Definir estado, posición actual, acciones y horizonte de predicción.
- Formular función objetivo y restricciones.
- Penalizar costos de transacción, cambios excesivos de posición y exposición.
- Implementar primero una formulación pequeña con CVXPY y un solver compatible.
- Comparar con políticas de referencia bajo las mismas condiciones.

Entregables:
- Formulación matemática documentada.
- Simulador de decisiones.
- Gráficas de posición/acciones y análisis de sensibilidad.
- Pruebas de cumplimiento de restricciones.

### P4. Inferencia en FPGA

**Pregunta:** ¿Puede una implementación parcial en FPGA reducir o hacer más predecible la latencia sin degradar demasiado las salidas del modelo?

Tareas:
- Establecer benchmark de software.
- Seleccionar un modelo compatible con el presupuesto de recursos.
- Explorar cuantización y aritmética de punto fijo.
- Diseñar el módulo RTL y un testbench con vectores de referencia.
- Medir latencia, diferencia numérica y recursos de síntesis.
- Medir energía solo si existe un método de medición fiable.

Entregables:
- RTL y testbench.
- Comparación con el modelo de software.
- Reporte de latencia y recursos.

### P5. Backtesting y robustez

**Pregunta:** ¿La decisión conserva valor después de costos de ejecución y cambios de condiciones de mercado?

Tareas:
- Modelar spread, comisiones y deslizamiento cuando los datos permitan estimarlos.
- Evitar fuga de información y sesgo de selección.
- Medir retorno neto, volatilidad, drawdown, turnover y exposición.
- Probar diferentes períodos y escenarios de costos.
- Documentar resultados desfavorables, no solo los mejores.

Entregables:
- Motor de backtesting.
- Reporte de desempeño y riesgo.
- Análisis de sensibilidad y limitaciones.

### P6. Integración y benchmark

**Pregunta:** ¿Qué aporta cada componente y cuál es el costo de esa mejora?

Comparaciones mínimas:
1. Estrategia de referencia sin ML.
2. ML + MPC ejecutados en CPU.
3. La misma inferencia ejecutada en FPGA, con el mismo MPC en CPU.

Medir por separado:
- Latencia de inferencia.
- Latencia de la decisión completa.
- Métricas predictivas.
- Desempeño financiero neto y riesgo.
- Recursos de FPGA y consumo energético, si es medible.

Entregables:
- Benchmark reproducible.
- Demostración integrada o modular.
- Informe final, póster o presentación técnica.

## 6. Checklist de arranque: primeros 14 días

- [ ] Crear repositorio y documento maestro.
- [ ] Especificar pregunta, hipótesis, variable objetivo, horizonte y métricas.
- [ ] Comparar fuentes de datos y revisar licencia, cobertura y granularidad.
- [ ] Cargar los datos y auditar timestamps, faltantes, duplicados y consistencia.
- [ ] Construir gráficos iniciales de variables y microestructura.
- [ ] Definir una predicción y una política de referencia.
- [ ] Diseñar la separación cronológica de entrenamiento, validación y prueba.
- [ ] Definir interfaces entre predictor, controlador y simulador.
- [ ] Publicar un primer informe con hallazgos, limitaciones y próximos pasos.

### Fuentes de datos candidatas

- **FI-2010:** conjunto de referencia utilizado en investigación sobre predicción del precio medio a partir de datos de libro de órdenes.
- **LOBSTER:** datos de libro de órdenes de acciones estadounidenses; verificar acceso, cobertura y condiciones de uso.

No elegir definitivamente un dataset hasta confirmar que contiene los campos, granularidad y derechos de uso necesarios para el protocolo.

## 7. Métricas de evaluación

| Dimensión | Métricas sugeridas |
|---|---|
| Predicción | Exactitud balanceada, precisión, calibración y resultados por horizonte |
| Finanzas | Retorno neto, costos, volatilidad, drawdown, turnover y exposición |
| Control | Cumplimiento de restricciones, comportamiento de acciones y sensibilidad a parámetros |
| Hardware | Latencia mediana y p95/p99, recursos lógicos, memoria y potencia si se mide |
| Robustez | Diferentes períodos, regímenes de mercado y escenarios de costos |

Definir las métricas principales antes de ajustar modelos. La exactitud predictiva no es equivalente a rentabilidad y ninguna métrica aislada demuestra que una estrategia sea económicamente viable.

## 8. Stack tecnológico

| Área | Herramientas iniciales |
|---|---|
| Datos y análisis | Python, NumPy, pandas, matplotlib |
| ML | scikit-learn; XGBoost como opción |
| Optimización/MPC | CVXPY y solver compatible |
| Simulación | Motor propio de backtesting con costos explícitos |
| Hardware | Verilog, Icarus Verilog y herramientas compatibles con la FPGA objetivo |
| Reproducibilidad | Git, entornos fijados, configuración y registro de experimentos |
| Documentación | Markdown, notebooks e informes técnicos |

## 9. Estructura del repositorio

```text
quant-control-fpga/
├── README.md
├── docs/
│   ├── research-plan.md
│   ├── literature-review.md
│   ├── experimental-protocol.md
│   └── decisions-log.md
├── data/
│   └── README.md
├── 01-market-microstructure/
├── 02-ml-price-prediction/
├── 03-mpc-inventory-control/
├── 04-fpga-inference/
├── 05-realistic-backtesting/
├── 06-system-benchmark/
├── reports/
└── requirements.txt
```

No subir datos restringidos, credenciales, claves ni archivos grandes sin necesidad. Documentar cómo obtener los datos y cómo reproducir los experimentos.

## 10. Protocolo de rigor experimental

- Separar los datos cronológicamente; no mezclar aleatoriamente eventos temporales cuando eso cause fuga.
- Ajustar transformaciones y parámetros usando solo datos permitidos en cada etapa.
- Mantener un conjunto de prueba final sin utilizar durante la selección del modelo.
- Incluir costos de transacción y supuestos de ejecución explícitos.
- Comparar sistemas bajo los mismos datos, ventanas y reglas de evaluación.
- Registrar configuraciones, versiones, semillas y resultados.
- Reportar resultados negativos y limitaciones.
- No presentar backtests como garantía de rentabilidad futura.

## 11. Riesgos y mitigaciones

| Riesgo | Mitigación |
|---|---|
| Datos insuficientes o inaccesibles | Evaluar alternativas al inicio y verificar licencia |
| Señal predictiva débil | Mantener un baseline; revisar horizonte y variables sin contaminar la prueba |
| MPC demasiado complejo | Comenzar con una formulación pequeña y restricciones verificables |
| Recursos FPGA insuficientes | Sintetizar módulos pequeños y medir antes de ampliar |
| FPGA no mejora la latencia total | Medir inferencia, transferencia y decisión completa por separado |
| Cronograma demasiado ambicioso | Priorizar P1–P3; tratar P4 como prototipo incremental |

## 12. Lecturas iniciales

- Åström y Murray, *Feedback Systems*: <https://fbsbook.org/>
- Rawlings, Mayne y Diehl, *Model Predictive Control: Theory, Computation, and Design*: <https://sites.engineering.ucsb.edu/~jbraw/mpc/>
- Boyd y Vandenberghe, *Convex Optimization*: <https://web.stanford.edu/~boyd/cvxbook/>
- Briola et al., *Deep limit order book forecasting: a microstructural guide*: <https://pmc.ncbi.nlm.nih.gov/articles/PMC12315853/>
- *LightTrader: A Standalone High-Frequency Trading System with Deep Learning Inference Accelerators and Proactive Scheduler*: <https://pure.kaist.ac.kr/en/publications/lighttrader-a-standalone-high-frequency-trading-system-with-deep-/>

Estas lecturas son un punto de partida, no una revisión sistemática del estado del arte. Verificar bibliografía, versiones y pertinencia antes de citar en un informe formal.

## 13. Registro de decisiones y experimentos

Para cada experimento, guardar:
- ID y fecha.
- Pregunta o hipótesis que evalúa.
- Datos y período utilizados.
- Configuración, versiones y parámetros.
- Referencia con la que se compara.
- Resultados principales y secundarios.
- Limitaciones y posibles fuentes de sesgo.
- Decisión siguiente.

## 14. Hitos

| Hito | Condición de avance |
|---|---|
| M1 · Datos | Datos auditados y protocolo temporal válido |
| M2 · Predicción | Modelo reproducible y evaluación fuera de muestra |
| M3 · Control | MPC funcional, restricciones verificadas y referencias |
| M4 · Hardware | Inferencia contrastada con software y recursos medidos |
| M5 · Robustez | Costos, riesgo y sensibilidad incorporados |
| M6 · Investigación | Comparación final responde la pregunta central |

## 15. Resultado esperado

Al terminar el plan se busca tener:

- Un estudio reproducible de datos y microestructura.
- Un modelo de ML sencillo y evaluado.
- Un controlador MPC documentado matemáticamente.
- Un módulo de inferencia FPGA verificado.
- Un backtest con costos y riesgo.
- Un benchmark CPU/FPGA.
- Un informe integrado que determine si la combinación aporta valor y bajo qué condiciones.

**La contribución principal será la evaluación rigurosa de la interacción entre predicción, control, costos y hardware**, no la promesa de una estrategia rentable.

---

## Registro de avance

- [ ] P1 iniciado
- [ ] P1 completado
- [ ] P2 completado
- [ ] P3 completado
- [ ] P4 completado
- [ ] P5 completado
- [ ] P6 completado

**Última actualización:** YYYY-MM-DD

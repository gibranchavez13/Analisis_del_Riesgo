# Guía de preparación de la exposición final: GMEXICOB

Documento de estudio del equipo; **no es la presentación ni un guion para leer**. Propone cuatro hallazgos, una decisión y una ruta de 14 minutos más un minuto de margen; las preguntas ocupan los cinco minutos posteriores. Se asume un equipo de cuatro integrantes, consistente con el README.

Se revisaron únicamente el README como orientación y los cinco Rmd principales como evidencia. No se ejecutaron análisis, descargas ni compilaciones. Las cifras escritas en las interpretaciones de los Rmd se conservan con su precisión original; las salidas dinámicas se identifican como `[valor del chunk <etiqueta> al compilar]`, junto con la fila u objeto correspondiente. Los chunks sin etiqueta se localizan por sección y objeto, sin inventar nombres. Las tablas breves sugeridas son selecciones de resultados existentes, no cálculos nuevos.

## 1. Hilo narrativo y mapa de la decisión

Grupo México combina minería, transporte e infraestructura, pero la exposición al cobre hace que una empresa financieramente sólida pueda sufrir pérdidas bursátiles profundas y recuperaciones largas. Al modelar esa exposición aprendimos que la volatilidad cambia y que actualizarla ayuda a seguir el riesgo, aunque ningún modelo de octubre anticipó la magnitud de los mayores movimientos. Al pasar a una cartera, importan las covarianzas, las pérdidas de cola y la validación del VaR: repartir capital puede reducir el riesgo, pero una prueba favorable no garantiza protección futura. La optimización conserva GMEXICOB con menor peso y reduce el riesgo estimado a costa de mayor concentración en otras emisoras, por lo que proponemos incluirla con exposición limitada y seguimiento explícito.

| Eslabón | Pregunta que resuelve | Aporte a la decisión |
|---|---|---|
| Hallazgo 1: pérdidas profundas | ¿Qué riesgo merece atención? | No confundir solvencia empresarial con estabilidad de la acción. |
| Hallazgo 2: volatilidad dinámica | ¿Qué cambió al modelar? | Usar EWMA como seguimiento provisional, sin creer que anticipa cada shock. |
| Hallazgo 3: cartera y validación | ¿Qué cambia al combinar activos? | Medir pérdidas conjuntas; contrastar VaR, ES y excepciones. |
| Hallazgo 4: optimización y concentración | ¿Qué asignación resulta defendible? | Reducir el peso de GMEXICOB, sin adoptar mecánicamente el mínimo de varianza. |

### Mapa de evidencia: un visual y un número por hallazgo

| Hallazgo | Visual que respalda | Número que hay que decir en voz alta | Fuente |
|---|---|---|---|
| 1. Pérdidas profundas | Figura 1 (drawdown) + Tabla 1 | **−46.47%** en 2022: 149 días hábiles hasta el mínimo y 364 más para recuperar | Parte 2 |
| 2. Volatilidad dinámica | Figura 2 (octubre 2026) + Tabla 2 (RMSE) | EWMA **7.282×10⁻⁴** frente a MA **7.284×10⁻⁴**: gana por muy poco; el shock del 9 oct (**4.9%**) superó todos los pronósticos | Parte 4 |
| 3. Cartera y validación | Figura 3 (backtesting) + Tabla 3 | VaR 99%: **4** violaciones el histórico y **8** el normal, con **5** esperadas en 500 días | Parte 5 |
| 4. Optimización y concentración | Figura 4 (pesos y contribuciones) + Tabla 4 | GMEXICOB pasa de **16.67% a 11.70%** de peso; aportaba **22.42%** del riesgo | Parte 5 |
| Decisión | Figura 1 + Figura 4 | Incluir con **≈11.7%** | Partes 2 y 5 |

Las imágenes están en `imagenes/exposicion/` y se sacaron tal cual de los HTML compilados de cada parte: no son gráficas nuevas.

La exposición se organiza por estas decisiones, **no por el orden de las cinco entregas**. Los resultados de distintas partes sirven a un mismo argumento.

## 2. Punto 1: el riesgo del activo que merece más atención

### Hallazgo y razón de selección

**El riesgo prioritario es el de mercado asociado al ciclo del cobre y al entorno económico: GMEXICOB puede sufrir caídas profundas aun con fundamentos financieros favorables.** Se elige porque une la naturaleza del negocio con una pérdida observada y con la capacidad de mantener la inversión durante la recuperación.

### Evidencia y visual que se reutiliza

| Evidencia | Fuente exacta | Cifras que se pueden afirmar |
|---|---|---|
| Exposición del negocio | [Parte 1](Proyecto_parte_1.Rmd), §2.1 y §6, «Riesgo financiero» | En 2025, minería representa **80.1% de las ventas consolidadas**; el cobre, **76.7% de las ventas mineras**. No son porcentajes sobre el mismo denominador. |
| Fortaleza financiera relativa | Parte 1, tabla de §3 y §3.3 | Deuda bancaria/EBITDA: **1.24x en 2023 y 0.96x en 2025**. El descenso del cociente no significa que la deuda nominal haya caído. |
| Episodio principal: 2022 | [Parte 2](Proyecto_parte_2.Rmd), «Comportamiento general del activo y periodos relevantes» y «Máximo drawdown»; chunk `top5` | Drawdown de **46.47%**, episodio marzo–octubre de 2022; recuperación del máximo previo el **9 de abril de 2024**. |
| Perspectiva histórica | Parte 2, `max_drawdown`, `top5` y chunk sin etiqueta con `chart.Drawdown` | Máximo drawdown de **84.01%**; episodio iniciado el **18 de enero de 2000**, mínimo el **2 de enero de 2002**, recuperación el **21 de diciembre de 2004**. |

#### Figura 1. Drawdown histórico de GMEXICOB (2000–jun 2026)

![Drawdown histórico de GMEXICOB](imagenes/exposicion/fig1_drawdown_gmexicob.png)

*Fuente: `Proyecto_parte_2.html`, gráfica `chart.Drawdown` tras el chunk `top5`.*

**Cómo leerla en 20 segundos:** cada punto es cuánto está la acción por debajo de su máximo anterior. 0 = está en máximos. El valle de 2022 (≈ −0.46) es el que contamos. Los valles de 2002 (≈ −0.84) y 2008 (≈ −0.77) son más profundos, pero los usamos solo como contexto: el riesgo no es nuevo.

#### Tabla 1. Los cinco peores drawdowns (`table.Drawdowns`, parte 2)

| # | Inicio | Mínimo | Recuperación | Caída | Días hasta el mínimo | Días para recuperar |
|---:|---|---|---|---:|---:|---:|
| 1 | 2000-01-18 | 2002-01-02 | 2004-12-21 | −84.01% | 512 | 774 |
| 2 | 2007-10-30 | 2008-11-20 | 2009-10-15 | −76.86% | 268 | 227 |
| **3** | **2022-03-25** | **2022-10-24** | **2024-04-09** | **−46.47%** | **149** | **364** |
| 4 | 2018-01-29 | 2018-11-26 | 2020-07-28 | −41.49% | 209 | 418 |
| 5 | 2011-01-04 | 2011-10-04 | 2013-01-02 | −37.18% | 191 | 309 |

*Días = días hábiles. En la diapositiva conviene mostrar solo las filas 1, 2 y 3.* **Qué decir:** en 2022 la acción tardó 149 sesiones en tocar fondo y 364 más en volver al máximo, cerca de dos años desde el inicio de la caída. Quien necesite liquidez en ese lapso vende con pérdida.

**Visual principal:** reutilizar la gráfica «Drawdown histórico de GMEXICOB» de la parte 2, situada inmediatamente después de `top5`. Acompañarla con una selección de las filas de 2022 y del máximo histórico de la tabla existente; no rehacer la serie. La muestra declarada es del **3 de enero de 2000 al 30 de junio de 2026**, con precios ajustados.

**Qué debe mirar la audiencia:** el eje vertical es la caída respecto al máximo previo, no el rendimiento anual; la profundidad indica pérdida y la extensión hasta regresar a cero indica tiempo de recuperación. Señalar primero 2022 y después el episodio histórico más profundo. La fecha de inicio del episodio bajo el máximo no equivale necesariamente al día exacto del máximo.

### Episodio y contexto: por qué mencionarlo

La parte 2, «Investigación de noticias y contexto por periodo», relaciona 2022 con inflación, endurecimiento monetario, preocupaciones sobre crecimiento y dificultades operativas en Cuajone. Vale la pena mencionarlo porque muestra mecanismos diferentes que pueden coincidir: demanda y precio de metales, descuento de flujos y producción. El propio Rmd aclara que el reporte empresarial del **27 de octubre** se publicó después del mínimo del **24 de octubre**: confirma condiciones del periodo, pero no puede presentarse como detonante de ese mínimo.

Frase oral: «El episodio es consistente con presiones macroeconómicas y operativas que recoge nuestro documento; no estimamos cuánto de la caída causó cada factor». No añadir noticias actuales. Cualquier contexto externo que se quisiera incorporar queda **a verificar** y fuera del argumento central.

### Interpretación técnica y conceptos a dominar

- **Drawdown:** distancia porcentual del precio ajustado al máximo alcanzado hasta entonces; una caída puede abarcar varios años. No es VaR ni probabilidad de una pérdida futura.
- **Riesgo sistemático y específico:** el ciclo económico afecta a muchos activos; una interrupción operativa tiene un componente propio. Diversificar puede reducir parte del segundo, sin eliminar el primero.
- **Solvencia frente a riesgo bursátil:** deuda/EBITDA describe capacidad financiera relativa; la acción se valora también por expectativas y tasas. El cociente bajo no asegura un precio estable.
- **Precio ajustado:** incorpora el tratamiento del proveedor para dividendos y splits; no es la cotización nominal exacta de cada fecha.

**Limitación concreta:** la asociación temporal con acontecimientos no identifica causalidad, y el máximo drawdown depende de la muestra. El 84.01% no es un techo de pérdida futura.

**Conexión:** «La caída muestra el tamaño del problema; ahora necesitamos saber si una volatilidad constante lo describe y qué aporta actualizar el riesgo».

### Preguntas probables

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué mercado y no crédito? | La parte 1 muestra mejora de deuda/EBITDA, mientras la exposición minera y los drawdowns hacen más relevante el riesgo de mercado para esta acción; no afirmamos que desaparezcan otros riesgos. |
| ¿El 46.47% fue el rendimiento anual de 2022? | No. Es pérdida desde un máximo hasta un mínimo; no compara únicamente apertura y cierre del año. |
| ¿El cobre causó toda la caída? | No lo demostramos. El Rmd documenta factores concurrentes, sin una estimación causal. |
| ¿El 84.01% ocurrió en 2008? | No. Corresponde al episodio 2000–2002. El drawdown con mínimo en noviembre de 2008 fue 76.86%, según la parte 2. |

## 3. Punto 2: lo que aprendimos al modelar el riesgo

### Hallazgo y razón de selección

**La volatilidad necesita actualizarse: EWMA ofrece una referencia diaria sencilla y competitiva, pero su ventaja es pequeña y no anticipa los mayores shocks.** Se elige porque cambia la lectura de «una acción tiene un nivel fijo de riesgo» a «el riesgo depende de la información reciente», y obliga a distinguir desempeño observado de superioridad general.

### Evidencia y visual que se reutiliza

| Evidencia | Fuente exacta | Resultado disponible |
|---|---|---|
| Variación temporal de la volatilidad | [Parte 3](Proyecto_parte_3.Rmd), §2.c, chunk sin etiqueta que imprime `est_por_anio`, y §2.d | Volatilidad anual aproximada de **33%–36%** en 2021, 2023, 2024 y 2025; cerca de **46% en 2022**. |
| Normalidad insuficiente | Parte 3, §3.a, chunk sin etiqueta que imprime `pruebas_normalidad` e interpretación | Curtosis de rendimientos **≈7.9**, frente a **3** normal; asimetría **≈−0.09** y p-valor de Jarque–Bera descrito como prácticamente cero. La prueba usa la serie histórica completa disponible hasta 2025, no solo 2021–2025. |
| Elección operativa de EWMA | [Parte 4](Proyecto_parte_4.Rmd), «Justificar la selección de λ» y «Conclusión» | **λ≈0.9685**, calibrado en entrenamiento mediante un objetivo equivalente a la log-verosimilitud normal, no elegido para minimizar el error de octubre. |
| Comparación de errores | Parte 4, `metricas_octubre` y párrafo posterior a `grafica_octubre` | Evaluación de **20 sesiones, del 5 al 30 de octubre de 2026**; véase selección de RMSE abajo. |
| Shock y actualización | Parte 4, `tabla_octubre` e interpretación | El **9 de octubre**, el rendimiento absoluto es **0.04906** y supera todos los pronósticos; el **12**, EWMA sube a **0.02055**, mientras el rendimiento absoluto del nuevo día es **0.00041**. Son valores diarios en decimal. |

**Tabla 2. RMSE de octubre 2026 (`metricas_octubre`, parte 4)**, sobre varianza diaria:

| Modelo | RMSE | Lectura correcta |
|---|---:|---|
| GARCH estático | 7.150 × 10⁻⁴ | Menor RMSE global; no incorpora los nuevos shocks de octubre. |
| EWMA a un paso | 7.282 × 10⁻⁴ | Menor RMSE entre los modelos actualizados a un paso. |
| MA a un paso | 7.284 × 10⁻⁴ | Resultado prácticamente empatado con EWMA. |
| GARCH a un paso | 7.318 × 10⁻⁴ | No mejora a EWMA en este criterio y periodo. |
| DDEWMA a un paso | 7.409 × 10⁻⁴ | Reacción más intensa no significa menor error. |

MA obtiene el menor MAE de varianza (**4.812 × 10⁻⁴**); EWMA, la menor «QLIKE de clase» (**176.65**). No hay un ganador en todos los criterios.

#### Figura 2. Volatilidad realizada frente a estimada (5–30 oct 2026)

![Volatilidad realizada vs estimada, octubre 2026](imagenes/exposicion/fig2_volatilidad_octubre.png)

*Fuente: `Proyecto_Parte_4.html`, chunk `grafica_octubre`.*

**Cómo leerla:** las barras grises son lo que se movió la acción cada día (|r_t|); las líneas de colores, lo que cada modelo esperaba (≈ 0.02, es decir, 2% diario). Hay que señalar tres cosas: 1) los días 9 y 22 las barras llegan a ≈ 0.05, más del doble de cualquier pronóstico; 2) después del shock, las líneas suben un poco: ahí se ve la actualización de EWMA, DDEWMA y GARCH; 3) el GARCH estático (morado, punteado) casi no se mueve.

> **Nota técnica:** este HTML se compiló el 5 nov a las 15:28 y el Rmd se editó por última vez ese mismo día a las 16:16. Las cifras de la Tabla 2 salen del texto del Rmd. Antes de exponer, conviene confirmar que la gráfica no cambió con esa última edición (coincide con lo que describe el texto).

**Tabla 2:** usar la Tabla 2 de arriba, con solo las filas EWMA, MA y GARCH estático en la diapositiva.

**Visual principal:** `grafica_octubre`, «Volatilidad realizada vs estimada (5–30 oct 2026)». **Qué mirar:** las barras representan `|r_t|`, las líneas estimaciones de desviación estándar diaria; señalar el shock del día 9 y la actualización posterior, además de la suavidad del GARCH estático. La tabla de RMSE evalúa varianzas contra `r_t²`: no confundir sus unidades con las del gráfico.

### Interpretación técnica y conceptos a dominar

- **EWMA:** `σ²(t+1) = λ σ²(t) + (1−λ) r²(t)`. Combina memoria y nueva información; λ alto conserva más memoria. Estima magnitud de incertidumbre, no dirección de la acción.
- **Un paso frente a origen fijo:** el primero incorpora información hasta la sesión anterior; GARCH estático mantiene el origen del pronóstico. Actualizar el estado no equivale a seleccionar parámetros usando el rendimiento futuro.
- **MA, DDEWMA y GARCH:** MA pondera observaciones dentro de una ventana; DDEWMA usa magnitudes absolutas y en estos episodios reacciona más; GARCH modela persistencia de la varianza. No hay que memorizar todo su código para explicar esta diferencia.
- **RMSE y MAE:** el primero penaliza más los errores grandes; el segundo resume error absoluto. Una diferencia pequeña no prueba superioridad estadística.
- **Colas pesadas:** la curtosis alta de los rendimientos ayuda a entender la insuficiencia de un GBM con volatilidad constante e innovaciones normales. No demuestra que todos los cuantiles históricos superen a los normales.
- **QLIKE de clase:** el código usa `promedio(f/y − log(f/y) − 1)`, con `y=r²`. El cociente está invertido respecto de la forma habitual; no atribuirle automáticamente las propiedades de esta última ni interpretarla como porcentaje.

**Limitación concreta:** son solo 20 sesiones y `|r_t|` es un proxy ruidoso, no la volatilidad condicional verdadera. Estar por encima del rendimiento absoluto no prueba sobreestimación de esa volatilidad. Además, la parte 4 advierte especificaciones de media diferentes para GARCH: ARMA(4,0) en el ajuste del Rmd y ARMA(2,1) en los Excel evaluados. No unir ambos como si fueran una sola especificación validada.

**Conexión:** «Una estimación diaria ayuda a vigilar la exposición, pero la decisión de cartera requiere traducirla a pérdidas conjuntas y comprobar cómo se comporta la medida». **EWMA no es el estimador de covarianzas del VaR de la parte 5**: allí se usa la covarianza muestral de 126 días. La conexión es conceptual, no una cadena de cálculo que los Rmd no hicieron.

### Preguntas probables

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué EWMA si GARCH tiene menos RMSE? | GARCH estático gana globalmente; elegimos EWMA para seguimiento con actualización diaria, por sencillez y el menor RMSE entre los de un paso. La diferencia con MA es mínima. |
| ¿Predijeron el shock del día 9? | No. Todos quedaron por debajo de la magnitud observada; después actualizaron su estimación. |
| ¿Una línea sobre la barra prueba exceso de riesgo estimado? | No. Una magnitud diaria observada no equivale a una desviación estándar condicional. |
| ¿Rechazar normalidad basta para descartar todos los modelos? | No. Permite reconocer límites y contrastarlos con pérdidas empíricas; una aproximación puede seguir siendo útil para seguimiento. |

## 4. Punto 3: qué cambia al pasar al portafolio

### Hallazgo y razón de selección

**El riesgo de la cartera depende de los movimientos conjuntos, y el VaR histórico móvil tuvo cobertura más cercana a la nominal sin que las pruebas rechazaran al normal.** Se elige porque conecta diversificación con evidencia de desempeño: una cifra de VaR necesita modelo, ventana, horizonte y validación.

### Cartera y comparación explícita

La [parte 5](Proyecto_parte_5.Rmd), `valor_inicial`, fija **100,000 MXN por emisora**, **600,000 MXN en total**, en ORBIA, WALMEX, GMEXICOB, ALSEA, GAPB y BBAJIOO; cada posición pesa **1/6**. Son pesos iguales por valor, no igual número de acciones ni igual contribución al riesgo. Se permiten acciones fraccionarias para el ejercicio.

La comparación de métodos conserva **la misma cartera inicial**. El histórico principal utiliza toda la muestra común; el normal utiliza los **126 rendimientos más recientes**. Para explicar diversificación se compara el VaR conjunto con la suma de VaR de las seis posiciones individuales bajo el mismo modelo normal. El cambio de pesos hacia otra cartera corresponde al hallazgo 4; no mezclar ambos contrastes.

### Evidencia, cifras pendientes y visuales

| Evidencia seleccionada | Chunk/sección de la parte 5 | Cifra o estado |
|---|---|---|
| Diversificación, 99%, un día | `var_individual` | Suma de VaR individuales **$23,571.87**; VaR conjunto normal **$12,138.03**; beneficio **$11,433.84 (48.51%)**. Si todo estuviera en GMEXICOB: **$29,318.39**. *(fuente: `Proyecto_parte_5.html`, salida de `var_individual`)* |
| VaR y ES históricos, 99%, un día | `var_hist_1d` | VaR 99% **$19,680.08 (3.28%)**; ES 99% **$30,503.88** (promedio de 24 escenarios). VaR 95% $10,590.25; VaR 97.5% $14,186.65. Sobre 600,000 MXN. *(fuente: `Proyecto_parte_5.html`, salida de `var_hist_1d`)* |
| Comparación de ventanas | `complementario` y su interpretación | Cuatro VaR al 99%: **[valor del chunk complementario al compilar]**, fila 99% de `compl`. El texto atribuye gran parte de la brecha diaria a la ventana. |
| Diseño de backtesting | `backtesting` | **500 días de prueba**; histórico móvil de **500** rendimientos frente a normal móvil de **126**. Horizonte de un día. |
| Frecuencia y pruebas, 99% | `pruebas_backtesting` | Violaciones (95/97.5/99%): histórico **23/13/4**, normal **20/14/8**, esperadas 25/12.5/5. Tasa al 99%: histórico **0.80%**, normal **1.60%**. p-valores de Kupiec: histórico 0.678/0.887/0.641; normal 0.288/0.673/0.215. P-valores de independencia y cobertura condicional: **[pendiente; no aparecen en el HTML]**. *(fuente: `Proyecto_parte_5.html`, salida de `pruebas_backtesting`)* |
| Resultado de validación | «Análisis e interpretación: ¿Qué resultados arroja el backtesting…?» y texto tras `grafica_backtesting` | El histórico se acerca más a la frecuencia nominal; **no se rechaza al 5%** la cobertura de Kupiec, independencia ni cobertura condicional en ninguno de los modelos. |
| Semáforo usado en el ejercicio | `basilea` | Ambos en **zona verde** en los últimos **250 días**, al 99%; recuentos: histórico **1**, normal **4** (`x250`). *(fuente: `Proyecto_parte_5.html`, salida de `basilea`)* El texto sitúa al normal en el límite superior verde. |

#### Figura 3. Backtesting: P&L diario real frente al VaR del día anterior (500 días, nov 2024–nov 2026)

![Backtesting del VaR histórico y paramétrico](imagenes/exposicion/fig3_backtesting.png)

*Fuente: `Proyecto_parte_5.html`, chunk `grafica_backtesting`.*

**Cómo leerla:** las barras son la ganancia o pérdida real de la cartera de $600,000 cada día. Las líneas son el −VaR que cada modelo pronosticó el día anterior: negra para el histórico, roja para el paramétrico normal. Cada marca es una violación (la pérdida fue mayor que el VaR). Hay que mirar el panel de 99%: desde oct 2025, la línea roja queda casi siempre *por encima* de la negra (el VaR normal es más chico), y por eso acumula más cruces: oct 2025, feb–mar 2026 y nov 2026. La peor pérdida (≈ −$27,000, abr 2025) rompió los dos modelos.

#### Tabla 3. Resumen del backtesting (`pruebas_backtesting` y `basilea`, parte 5)

| Modelo | Violaciones 95% (esp. 25) | 97.5% (esp. 12.5) | **99% (esp. 5)** | Tasa 99% | p-valor Kupiec 99% | Basilea, últimos 250 días |
|---|---:|---:|---:|---:|---:|---|
| Histórico móvil (500 obs.) | 23 | 13 | **4** | 0.80% | 0.641 | 1 violación · verde |
| Normal móvil (126 obs.) | 20 | 14 | **8** | 1.60% | 0.215 | 4 violaciones · verde (límite) |

**Qué decir:** ninguno se rechaza (p > 0.05). Aun así, el histórico queda más cerca de lo esperado en la cola del 99%, que es la que importa para pérdidas grandes, y el normal ya está en el borde de la zona amarilla.

#### Tabla 3b. Diversificación y cola de la cartera inicial (VaR 99%, 1 día, $600,000)

| Medida | Valor |
|---|---:|
| Suma de VaR individuales (normal) | $23,571.87 |
| VaR conjunto (normal) | $12,138.03 |
| Beneficio de diversificación | $11,433.84 (48.51%) |
| VaR histórico 99% | $19,680.08 (3.28%) |
| ES histórico 99% | $30,503.88 |
| Si todo estuviera en GMEXICOB (VaR normal 99%) | $29,318.39 |

**Qué decir:** poner los $600,000 solo en GMEXICOB tendría un VaR de $29,318, contra $12,138 de la cartera. Combinarla con otras cinco emisoras reduce el riesgo a menos de la mitad.

**Visual principal:** `grafica_backtesting`, conservando ambos paneles. **Qué mirar:** pérdidas observadas que cruzan el umbral de cada modelo, su localización temporal y el comportamiento de las líneas. Acompañar con solo las dos filas del 99% de `pruebas_backtesting`; indicar días de prueba y ventanas. El color verde es un resumen del semáforo aplicado en el Rmd, no una certificación regulatoria de esta cartera.

**Apoyo breve:** selección al 99% de `var_individual` y `var_hist_1d` para explicar covarianzas y severidad. Guardar `complementario` como respaldo para preguntas; no exhibir todas las tablas y niveles a la vez.

### Interpretación técnica y conceptos a dominar

- **Covarianzas y diversificación:** bajo el normal, `σ_P = √(w'Σw)` y `VaR = z_c V₀ σ_P` a un día con media despreciada. El VaR conjunto incorpora relaciones entre activos; la suma de VaR individuales equivale aquí a la referencia de correlación positiva perfecta. Su diferencia no es dinero ganado ni una pérdida evitada con certeza.
- **VaR:** cuantil de pérdida con confianza y horizonte definidos. El VaR al 99% admite una cola de excedencias; no es pérdida máxima. Los montos del Rmd se expresan positivos aunque el P&L adverso sea negativo.
- **ES:** pérdida media en esa cola; hace visible la severidad que el VaR no describe. La distancia ES–VaR por sí sola no prueba colas pesadas.
- **Ventana frente a distribución:** el histórico completo supera al normal reciente en la comparación principal. A ventanas iguales, el normal supera al histórico al 95% y 97.5%, y el histórico lo supera al 99%, según la interpretación de `complementario`. No atribuir toda la diferencia a normalidad; también cambian media y revaluación exponencial frente a lineal.
- **Backtesting:** se pronostica con información disponible antes del P&L que se compara. Kupiec evalúa frecuencia; Christoffersen, dependencia entre excepciones consecutivas; cobertura condicional combina ambas. No rechazo significa compatibilidad con las hipótesis, no probabilidad de que el modelo sea correcto.
- **Regla de raíz del tiempo:** para el VaR normal de varios días requiere ausencia de dependencia temporal relevante y varianza constante, además de los supuestos distributivos. La validación diaria no valida automáticamente 20 días.

**Limitación concreta:** las ventanas de ambos modelos son distintas y hay pocas excepciones esperadas en la cola del 99%, lo que limita la potencia de las pruebas. El backtesting valida el histórico **móvil**, no el histórico de toda la muestra ni la cartera optimizada. Mantiene las acciones de la posición actual, determinadas con precios finales: es una evaluación retrospectiva de esa posición, no el desempeño de una estrategia seleccionada al inicio del periodo. Las ventanas de estimación sí evitan anticipar rendimientos.

**Conexión:** «Repartir el capital ayuda, pero pesos iguales no significan riesgos iguales; ahora veamos qué ocurre al elegir pesos para reducir la varianza».

### Preguntas probables

| Pregunta | Respuesta corta |
|---|---|
| ¿Contra qué cartera compararon el VaR histórico y normal? | Es la misma cartera inicial de seis posiciones iguales por valor; cambia método y ventana. La comparación con pesos optimizados es un ejercicio separado. |
| ¿Por qué prefieren el histórico si el normal no se rechaza? | Por la cobertura descriptivamente más cercana a la nominal y el contraste de cola; no afirmamos superioridad estadística demostrada. |
| ¿El semáforo verde garantiza suficiencia? | No. Resume excepciones de una ventana concreta; no mide toda la severidad ni garantiza desempeño futuro. |
| ¿Menos excepciones siempre es mejor? | No. Un umbral excesivo también puede estar mal calibrado; interesa cercanía a la frecuencia nominal y comportamiento de las pérdidas. |
| ¿Pueden sumar el VaR de GMEXICOB y los demás? | La suma sirve como referencia bajo el normal; no equivale al VaR conjunto ni a aportaciones aditivas. Deben incorporarse las dependencias. |

## 5. Punto 4 adicional: reducir riesgo puede aumentar concentración

### Hallazgo y justificación

**La cartera de mínima varianza reduce el VaR y el ES histórico reportados, conserva GMEXICOB con menor peso y concentra más el capital en otras emisoras.** Es el hallazgo adicional porque convierte la medición en una asignación concreta y revela un costo de la mejora: menor volatilidad no equivale automáticamente a mayor diversificación.

### Evidencia y visual que se reutiliza

Fuente: parte 5, «Optimización del portafolio», chunks `optimizacion`, `tabla_pesos`, `tabla_riesgo_opt`, `grafica_opt`, y sus interpretaciones.

| Elemento de comparación | Cartera inicial | Cartera de mínima varianza |
|---|---|---|
| Capital y universo | 600,000 MXN; las seis emisoras | Mismo capital y universo; sin ventas en corto, suma de pesos igual a uno. |
| Peso de GMEXICOB | 1/6 (16.67%) | **11.70%**. Resto: WALMEX 30.77%, BBAJIOO 25.96%, ORBIA 12.99%, ALSEA 12.82%, GAPB 5.76%. |
| Contribución de GMEXICOB al riesgo | **22.42%** (supera su peso de 16.67%) | **11.70%**. WALMEX pasa de 9.72% a 30.77%. |
| VaR normal, 99%, un día | **$12,138.03** (σ diaria 0.870%) | **$11,314.76** (σ diaria 0.811%); **−6.78%**. |
| VaR histórico y ES histórico, 99%, un día | VaR **$19,680.08**; ES **$30,503.88** | VaR **$18,130.51 (−7.87%)**; ES **$27,914.25**. |
| Número efectivo de activos y cociente de diversificación | **6.00** y **1.942** | **4.71** y **1.927**. Beneficio de diversificación: $11,433.84 (48.51%) → $10,490.20 (48.11%). |

#### Figura 4. Pesos y contribuciones al riesgo: cartera inicial frente a mínima varianza

![Pesos y contribuciones al riesgo](imagenes/exposicion/fig4_pesos_contribuciones.png)

*Fuente: `Proyecto_parte_5.html`, chunk `grafica_opt`.*

**Cómo leerla:** en el panel izquierdo, gris es el peso inicial (todos 16.67%) y rojo el peso óptimo. En el panel derecho está cuánto del riesgo aporta cada emisora. El argumento está en la barra gris de GMEXICOB del panel derecho (22.42%), que es más alta que su barra gris del izquierdo (16.67%): con igual capital aportaba más riesgo que su parte. En la cartera óptima, peso y contribución coinciden (11.70%). WALMEX hace el camino inverso: su contribución sube de 9.72% a 30.77%, y por eso la cartera queda más concentrada.

**Tabla 4:** usar la tabla «Elemento de comparación» de arriba. En la diapositiva bastan tres filas: peso de GMEXICOB, VaR histórico 99% ($19,680 → $18,131, −7.87%) y número efectivo de activos (6.00 → 4.71).

**Visual principal:** `grafica_opt`, «Pesos y contribuciones al riesgo: inicial frente a mínimo VaR», acompañado por una selección de las filas de riesgo anteriores. **Qué mirar:** los pesos de GMEXICOB se reducen, los de WALMEX y BBAJIOO aumentan, y el panel de contribuciones muestra por qué igual capital no daba igual riesgo. Después señalar que los indicadores de concentración empeoran aun cuando cae la medida de riesgo.

**Sobre el “≈7%” del README:** es correcto si se dice el método. La reducción del VaR al 99% a un día es de **6.78% con el normal** y de **7.87% con el histórico**. Las cifras de esta tabla vienen de `Proyecto_parte_5.html` (salidas de `tabla_pesos` y `tabla_riesgo_opt`).

### Interpretación técnica y conceptos a dominar

- **Mínima varianza:** se minimiza `w'Σw`, con pesos no negativos que suman uno, usando Σ de 126 días. Bajo el VaR normal de media despreciada, capital y confianza fijos, minimizar varianza también minimiza ese VaR.
- **Alcance del óptimo:** no maximiza rentabilidad, no minimiza directamente ES ni VaR histórico y no incorpora costos de transacción o límites adicionales de concentración. Revaluar los escenarios históricos comprueba esa composición en esos datos, sin convertirla en un óptimo histórico.
- **Peso frente a contribución al riesgo:** el primero es fracción del capital; la contribución porcentual usada es `w_j(Σw)_j/(w'Σw)`. Contribución mayor que peso señala exposición desproporcionada bajo esa matriz, no causalidad sobre todas las pérdidas futuras.
- **Número efectivo de activos:** `1/Σw_j²`. Puede disminuir aunque todas las posiciones sigan positivas. Contar emisoras no basta para medir concentración.
- **Por qué se mantiene GMEXICOB:** importan sus covarianzas con el resto, no solo su volatilidad aislada. La parte 5 señala el papel de su correlación con WALMEX; correlación **−0.157**, celda WALMEX–GMEXICOB, matriz `Rcor` definida en `ventana_6m`.

**Limitación concreta:** los pesos se estiman con solo 126 días, son sensibles a cambios de covarianza y no cuentan con validación posterior de la cartera optimizada. La reducción observada no demuestra mejor rentabilidad ni menor riesgo en una crisis futura.

**Conexión con la decisión:** «La evidencia apoya conservar una participación menor en GMEXICOB, pero también exige vigilar la concentración que trasladamos a otros activos».

### Preguntas probables

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué no eliminar GMEXICOB si es volátil? | El óptimo del ejercicio conserva una participación porque las covarianzas también importan. No hicimos un contraste específico de cartera con y sin ella. |
| ¿La cartera óptima está más diversificada? | No según los indicadores reportados: bajan número efectivo de activos y cociente de diversificación. El menor riesgo viene de la nueva combinación de exposiciones. |
| ¿Ganará más que la de pesos iguales? | No lo sabemos. El objetivo fue mínima varianza, sin optimizar rendimiento esperado ni probar desempeño futuro. |
| ¿Por qué no adoptar hoy los pesos exactos? | Son una referencia de una ventana corta; faltan estabilidad posterior, costos y condiciones del inversionista. |

## 6. Cierre: recomendación concreta y dato decisivo

**Recomendación del ejercicio:** incluir GMEXICOB dentro de una cartera diversificada, con una participación **menor al 1/6 de la cartera inicial**, sin apalancamiento y sujeta a capacidad de sostener pérdidas. Como referencia de asignación, el peso de mínima varianza de `tabla_pesos`: **≈11.7% (frente a 16.67% inicial)**. La razón para reducirlo es que, con pesos iguales, GMEXICOB aportaba **22.42% del riesgo** con solo 16.67% del capital; en la cartera óptima su contribución baja a 11.70%. Ese 11.7% es una referencia estimada con 126 días, no un peso para fijar.

**Dato propio que más pesa:** el **drawdown de 46.47% de 2022 y la recuperación hasta abril de 2024**, de la parte 2. Es decisivo porque muestra simultáneamente pérdida profunda y tiempo de espera: una buena empresa puede ser incompatible con necesidades de liquidez o baja tolerancia a pérdidas. La reducción del peso de GMEXICOB en la optimización y su contribución inicial superior a su peso refuerzan la propuesta de limitar exposición, pero no sustituyen esa capacidad de mantenerla. La conexión: el drawdown dice *cuánto puede doler* GMEXICOB; el 22.42% frente a 16.67% dice *por qué conviene que pese menos* dentro de la cartera.

**Condiciones de seguimiento propuestas:** usar EWMA como indicador diario provisional de la acción; contrastar el riesgo de la cartera con VaR histórico y ES, manteniendo el normal reciente como referencia; revisar excepciones y concentración. Son reglas de decisión propuestas, no un sistema integrado que se haya probado en los Rmd. Los análisis de estabilidad o desempeño posterior mencionados aquí son condiciones para una adopción futura, no tareas realizadas en esta preparación.

**Qué haría cambiar la recomendación:**

- No incluirla si el inversionista necesita retirar capital durante una caída o no puede absorber el ES y pérdidas mayores que el VaR.
- Reducir o suspender la exposición si las excepciones se vuelven persistentemente incompatibles con la cobertura o si cambian las covarianzas y desaparece la compensación observada con otros activos.
- Revisar la propuesta si la reducción de riesgo desaparece en periodos posteriores, si la concentración resultante no es tolerable o si los costos de rebalanceo absorben su utilidad. No hay evidencia aquí para recomendar aumentar el peso.

**Cierre oral sugerido:** «Sí incluiríamos GMEXICOB, con un peso cercano a 11.7% en lugar de 16.67% y sujeto a capacidad de mantener la inversión. La caída de 46.47% de 2022 y su recuperación hasta 2024 pesan más que la trayectoria ascendente del precio. Nuestros modelos ayudan a medir y repartir el riesgo; sus ventanas, sus supuestos y la mayor concentración de la cartera optimizada impiden tratarlos como garantías».

## 7. Estructura futura de diapositivas y tiempos

Esto es un esquema de preparación: no se crea una presentación. Los tiempos son una propuesta de ensayo, no cifras empíricas del proyecto.

| Diapositiva | Tiempo | Mensaje y visual existente | Responsable |
|---|---:|---|---|
| 1. Decisión que queremos fundamentar | 0:45 | Pregunta «¿Incluir GMEXICOB y bajo qué condiciones?» y extracto breve de negocio de parte 1, §2.1. Presentar el hilo. | A |
| 2. Solidez no evita caídas profundas | 2:15 | `chart.Drawdown` de parte 2 y filas seleccionadas de `top5`; destacar 2022. Cifras de exposición minera como contexto. | A |
| 3. Actualizar el riesgo ayuda, anticipar cada shock no | 2:45 | `grafica_octubre` de parte 4 y tabla breve de RMSE existente. Una frase sobre volatilidad anual y colas de parte 3. | B |
| 4. Las pérdidas dependen de la combinación | 1:30 | Selección al 99% de `var_individual` y `var_hist_1d`, parte 5. Rotular capital, un día y ventanas. | C |
| 5. Evidencia de validación y su alcance | 2:00 | `grafica_backtesting` y las dos filas al 99% de `pruebas_backtesting`; conclusión de `basilea`. | C |
| 6. Menor riesgo, mayor concentración | 2:45 | `grafica_opt` y selección de `tabla_riesgo_opt`, parte 5; peso de GMEXICOB y comparación con cartera inicial. | D |
| 7. Incluir con exposición limitada | 2:00 | Reutilizar la fila de 2022 de `top5` y la fila GMEXICOB de `tabla_pesos`; recomendación, dato decisivo y condición de cambio. | D, con síntesis breve de A, B y C |
| **Total de contenido** | **14:00** | **Un minuto de margen hasta 15:00; después, cinco minutos de preguntas.** | Equipo |

En el cierre, reservar aproximadamente medio minuto por integrante para su implicación: A, tolerancia a pérdida; B, seguimiento imperfecto; C, validación y ES; D, asignación y decisión. Ensayar el total incluyendo transiciones, sin agotar el margen con material adicional.

**Respaldo para preguntas, sin tiempo en el relato principal:** tabla `complementario` de parte 5; definiciones de pruebas; `pruebas_normalidad` de parte 3; `tabla_contraste_mc` de parte 5. Esta última usa **100,000 escenarios** para una posición individual de **100,000 MXN**: VaR 99% **$5,028.61**; ES GBM **$5,734.04** frente a ES histórico **$6,775.22** *(fuente: `Proyecto_parte_5.html`, salida de `tabla_contraste_mc`)*. Sirve para responder que más simulaciones reducen error numérico, no corrigen un supuesto distributivo insuficiente. No sumar ese VaR individual al VaR de cartera.

### Figuras de respaldo (solo si preguntan)

#### Figura A1. Monte Carlo de GMEXICOB, posición de $100,000

![Distribución simulada de P&L de GMEXICOB](imagenes/exposicion/figA1_montecarlo_gmexicob.png)

*Fuente: `Proyecto_parte_5.html`, sección de simulación.* **Para qué sirve:** si preguntan «¿y el modelo GBM?». La campana es simétrica y de colas delgadas. Su ES ($5,734) es menor que el ES histórico de la misma posición ($6,775): el GBM **subestima** la cola, lo cual conecta con la curtosis de ≈7.9 de la parte 3.

#### Figura A2. VaR de la cartera por método, horizonte y confianza

![VaR por método y horizonte](imagenes/exposicion/figA2_var_horizontes.png)

*Fuente: `Proyecto_parte_5.html`.* **Para qué sirve:** si preguntan por horizontes largos. Al 99% y 20 días, el histórico con ventana de h días (barra negra) supera a la regla √h (gris) y es cerca del doble del normal (rojo). Para estos horizontes, la regla √h y la normalidad se quedan cortas.

## 8. Reparto sugerido y dominio individual

| Integrante | Aporte sustantivo | Lo que debe poder explicar sin leer | Implicación personal para la conclusión |
|---|---|---|---|
| A | Prioriza riesgo de mercado y contextualiza 2022. | Denominadores del negocio, drawdown, recuperación y límites de atribución de eventos. | «La fortaleza financiera no me basta: necesito poder sostener una pérdida profunda». |
| B | Defiende EWMA con comparación justa. | Diferencia entre varianza y volatilidad, un paso y estático, proxy y riesgo verdadero. | «El modelo cambió mi confianza en un pronóstico: actualizar ayuda, pero no anticipa cada shock». |
| C | Explica pérdidas conjuntas y validación. | VaR frente a ES, ventanas, Kupiec, independencia y alcance del no rechazo. | «Una medida favorable necesita comprobar cobertura y severidad, no solo dar una cifra baja». |
| D | Convierte resultados en asignación y cierra. | Pesos frente a contribuciones, objetivo de mínima varianza y concentración. | «Reducir riesgo no equivale a repartir mejor el capital; el peso óptimo requiere juicio». |

Las frases de impacto son propuestas: cada integrante debe adaptarlas a algo que realmente aprendió y acompañarlas con un resultado. No inventar experiencias personales. Nadie queda encargado solamente de portada, definiciones o agradecimientos.

**Coordinación:** A entrega a B el problema de medir una exposición cambiante; B entrega a C la necesidad de convertir incertidumbre en pérdidas; C entrega a D la pregunta de cambiar pesos. En preguntas, responde primero quien domina el tema y otro añade únicamente la limitación que falte. Todos deben poder defender la recomendación, el dato decisivo y por qué no se interpreta «verde» como garantía.

**Ensayo de dominio:** explicar cada visual con tres frases propias: qué compara, qué resultado importa y qué no permite concluir. Pedir a otro integrante que cuestione el denominador, horizonte o ventana. Si falta una cifra dinámica, identificar la celda pendiente; nunca improvisar el importe.

## 9. Checklist contra las dos rúbricas

| Rúbrica y criterio | Evidencia prevista / comprobación antes de exponer |
|---|---|
| R1, selección e integración, 25 | [ ] Cuatro hallazgos conectados; al menos tres llevan evidencia visible. [ ] El hilo termina en una decisión y no recuenta entregas. |
| R1, evidencia e interpretación, 25 | [ ] Cada hallazgo tiene fuente, qué mirar, concepto y limitación. [ ] EWMA solo gana RMSE entre los de un paso. [ ] Se distingue efecto de método y ventana en VaR. |
| R1, conclusión y decisión, 20 | [ ] Inclusión condicionada y peso menor al inicial. [ ] Dato decisivo: caída y recuperación de 2022. [ ] Se explica qué haría cambiar la decisión. |
| R1, claridad, 10 | [ ] Un mensaje por diapositiva; gráficos legibles. [ ] Ensayo completo dentro de 15 minutos. |
| R1, participación y dominio, 20 | [ ] Cada persona interpreta evidencia y aporta al cierre. [ ] Todos responden una pregunta fuera de su bloque. |
| R2, organización lógica, 15 | [ ] Riesgo → modelo → cartera/validación → asignación → decisión, con transiciones ensayadas. |
| R2, dominio sin leer, 15 | [ ] Se explica cada gráfico sin recitar texto o fórmulas. [ ] Se reconoce incertidumbre sin evadir la pregunta. |
| R2, gráficos/tablas, 15 | [ ] Título, fecha, horizonte, unidades y ventana visibles. [ ] Los extractos preservan etiquetas y no alteran resultados. |
| R2, lenguaje y tiempo, 15 | [ ] Se dice «umbral», «no rechazo» y «proxy» con precisión. [ ] Contenido ensayado en 14 minutos y margen de uno. |
| R2, participación coordinada, 20 | [ ] Todos tienen una contribución técnica sustantiva, transiciones y una frase de cierre. |
| R2, impacto personal, 20 | [ ] Cada integrante explica qué cambió en su criterio, usando una evidencia propia, sin inventar vivencias. |

### Control de evidencia y pendientes

- [x] Pesos, VaR/ES, diversificación, backtesting, Basilea y Monte Carlo tomados de `Proyecto_parte_5.html` (compilado después de la última edición del Rmd).
- [ ] Siguen pendientes: tabla `complementario`, p-valores de independencia y cobertura condicional, y fechas de `fecha_real`. Si se usan, sacarlos del HTML o del Rmd compilado.
- [ ] Fecha efectiva y tamaño de la muestra común de parte 5: del **8 de junio de 2017** (inicio de BBAJIOO) al **20 de noviembre de 2026**, **2,373 rendimientos**; fechas exactas de backtesting: **[valor del chunk backtesting al compilar]**, `fecha_real`. Descargar desde 2000 no implica que las seis acciones tengan datos desde ese año.
- [ ] Si se menciona el ≈7%, decir el método: −6.78% el normal y −7.87% el histórico (VaR 99%, 1 día).
- [ ] Distinguir periodos: parte 2 declara hasta junio de 2026; parte 3 tiene un encabezado «hasta lo que va 2026», pero su descarga termina en `2026-01-01`, y su interpretación se refiere a 2021–2025. No afirmar que sus estadísticas incluyen 2026. Parte 4 evalúa octubre de 2026; parte 5 solicita datos hasta `2026-11-21`, cuya última sesión efectiva queda pendiente.
- [ ] No confundir rendimiento anual simple de parte 2 con media de log-rendimientos anualizada de parte 3. No mezclarlos para explicar discrepancias sin aclarar la definición.
- [ ] Mantener precios ajustados, decimales frente a porcentajes, MXN y capital de referencia. El VaR individual de 100,000 MXN y el conjunto de 600,000 MXN no se comparan como si tuvieran igual base.
- [ ] Distinguir resultados cualitativos escritos en los Rmd de importes aún no visibles; conservar los «aproximadamente» de parte 3.
- [ ] No convertir la revisión de ventanas, costos o desempeño futuro propuesta en el cierre en un trabajo que ya se realizó.
- [ ] No afirmar causalidad de eventos, validación de la cartera óptima, superioridad estadística entre modelos o ausencia de riesgo por semáforo verde.

## 10. Glosario breve para todo el equipo

| Término | Significado operativo en esta exposición |
|---|---|
| Rendimiento simple / logarítmico | Cambio relativo del precio / logaritmo del cociente de precios. Los logarítmicos se suman en el tiempo; revaluar con su exponencial recupera el cambio simple. |
| Drawdown | Caída desde el máximo previo; mide profundidad y permite estudiar recuperación, sin asignar una probabilidad futura. |
| Volatilidad / varianza | Desviación estándar de rendimientos / su cuadrado. Deben llevar horizonte y unidades consistentes. |
| Volatilidad condicional | Incertidumbre estimada usando información disponible antes del rendimiento futuro. |
| Proxy | Referencia observable imperfecta: `r²` para varianza y `|r|` para magnitud diaria; no observación exacta de volatilidad condicional. |
| EWMA | Promedio exponencial que actualiza varianza y reduce gradualmente el peso de observaciones antiguas. |
| GARCH | Modelo de varianza condicional con efecto de shocks pasados y persistencia. |
| RMSE / MAE | Raíz del error cuadrático medio / error absoluto medio; menores valores describen mayor cercanía al proxy en el periodo comparado. |
| Colas pesadas / curtosis | Mayor presencia de extremos frente a una referencia normal; la curtosis resume una característica de forma, no toda la distribución. |
| Covarianza / correlación | Medida de variación conjunta / versión estandarizada. Determinan cómo se combinan los riesgos de las posiciones. |
| VaR | Cuantil de pérdida para una confianza y horizonte definidos; se puede superar. |
| ES | Pérdida media en la cola más allá del umbral; complementa la severidad que no muestra el VaR. |
| Excepción o violación | Pérdida observada que supera el VaR pronosticado. Algunas son compatibles con una calibración correcta. |
| Backtesting | Contraste retrospectivo entre pronósticos y pérdidas posteriores, cuidando no usar rendimientos futuros en la estimación. |
| Kupiec / Christoffersen | Pruebas de frecuencia de excepciones / independencia entre excepciones; cobertura condicional combina ambas. |
| P-valor | Compatibilidad de una estadística al menos tan extrema con la hipótesis evaluada; no probabilidad de que el modelo sea verdadero. |
| Mínima varianza | Pesos que minimizan varianza bajo una matriz estimada y restricciones; no promesa de rentabilidad ni seguridad futura. |
| Contribución al riesgo | Participación de una posición en el riesgo agregado bajo la descomposición usada; incorpora covarianzas y puede diferir de su peso de capital. |
| Número efectivo de activos | Inverso de la suma de pesos al cuadrado; resume concentración del capital. |
| GBM / Monte Carlo | Modelo de precio con log-rendimientos normales / procedimiento de simulación. Muchas simulaciones no corrigen una distribución mal especificada. |

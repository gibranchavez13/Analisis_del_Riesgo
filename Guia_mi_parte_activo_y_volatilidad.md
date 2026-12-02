# Mi parte: el activo y su riesgo + hallazgo 2 (volatilidad)

Guía personal para exponer las **diapositivas 2 y 4** de `presentacion[1].html` y la frase del integrante B en la **diapositiva 9**. Todas las cifras salen de las partes 1, 3 y 4 del proyecto y de la propia presentación. No hay análisis nuevos.

---

## 0. Mi bloque de un vistazo

| Diapositiva | Tiempo | Qué tengo que lograr | Paso la palabra a… |
|---|---:|---|---|
| 1 (portada) + 2 (el activo) | 0:45 | Que entiendan que Grupo México **vive del cobre** y que vamos a decidir **con qué peso** incluirla. | Quien presenta el drawdown (diap. 3) |
| 4 (volatilidad) | 2:45 | Que entiendan que **el riesgo cambia** y que actualizarlo ayuda, pero **nadie anticipó el 9 de octubre**. | Quien presenta el riesgo en cartera (diap. 5) |
| 9 (ruta completa) | 0:15 | Mi frase personal: qué cambió en mi lectura. | Siguiente integrante |
| **Total** | **3:45** | | |

> **Ojo con la presentación:** el HTML asigna la diapositiva 2 al "Integrante A" (que también hace la 3) y la 4 al "Integrante B". Si yo hago la 2 y la 4, hay que acordar quién abre la 3 y ensayar las dos entregas de palabra. Si no, conviene cambiar las etiquetas A/B en las notas del presentador.

**Cómo conecta mi parte con la conclusión del equipo** (esto lo evalúa la rúbrica de dominio individual):
- La **diapositiva 2** plantea la pregunta (¿incluir GMEXICOB y con qué peso?) y explica *por qué* su riesgo es de mercado: depende del cobre.
- La **diapositiva 4** aporta la herramienta de **seguimiento** que usa la decisión final: "seguir la acción con EWMA cada día" (diap. 8). También pone el límite: ese seguimiento **reacciona, no anticipa**. Por eso la recomendación pide poder aguantar una caída y no confía en que un modelo avise a tiempo.

---

## 1. Diapositiva 2: a qué se dedica Grupo México y cuál es su riesgo

### 1.1 Lo que tengo que decir (guion de ~45 s, con mis palabras)

> "Buenas tardes, somos Gibrán, Carlos, Pablo y Carlos. Vamos a responder cuánto riesgo aporta la acción de Grupo México a una cartera y con qué peso la incluiríamos.
>
> Grupo México tiene tres negocios: minería, transporte ferroviario e infraestructura. Pero el que manda es la minería: en 2025 fue el **80.1%** de las ventas, y de lo que vende minería, el **76.7%** es cobre. Ojo, cada porcentaje tiene su propio total.
>
> Por eso, aunque la empresa esté sana, el precio de su acción se mueve con el cobre y con la economía global. Ese es el riesgo que vamos a seguir en cuatro pasos: pérdidas profundas, volatilidad que cambia, riesgo en cartera y peso de la acción."

**Qué señalar en la pantalla:** la barra de arriba (ventas totales, con el tramo rojo de minería) y la de abajo (solo ventas mineras, con el cobre). La de abajo empieza debajo del tramo rojo porque es *una parte de* la minería.

### 1.2 Lo que debo saber del negocio (por si preguntan)

| Dato | Valor | Fuente |
|---|---|---|
| Qué es | Sociedad controladora mexicana, constituida en 1999. Opera con tres subsidiarias: **AMC** (minería), **GMXT** (transportes) y **MPD** (infraestructura). | Parte 1, §2.1 |
| Ventas 2025 | **US$18,176.7 millones** | Parte 1, §2.1 |
| Minería | US$14,562.0 millones = **80.1%** de las ventas | Parte 1, §2.1 |
| Cobre | **76.7% de las ventas mineras** (no del total) | Parte 1, §2.1 |
| Resto (transportes + infraestructura) | 19.9% = US$3,614.7 millones; a nueve meses de 2025, transportes ≈ 83% y infraestructura ≈ 17% de ese resto (aproximación) | Parte 1, §2.1 |
| Minería: qué hace | Extracción, fundición y refinación de cobre, molibdeno, zinc, plata, oro y plomo. Opera Southern Copper, Minera México y ASARCO. | Parte 1, §2.2 |
| Transportes | Ferromex, Ferrosur, Texas Pacifico y Florida East Coast Railway | Parte 1, §2.2 |
| Escala | ≈31,281 empleados (2025); opera en México, Perú, EE. UU. y España | Parte 1, §2.3 |
| Competidores mineros | BHP, Codelco, Freeport-McMoRan, Glencore | Parte 1, §2.3 |
| Ventas en dólares | ≈ **91%** de las ventas se factura en USD; parte de los costos está en pesos | Parte 1, §6 |
| Deuda bancaria / EBITDA | **1.24x (2023) → 0.96x (2025)** | Parte 1, §3.3 |
| Hechos recientes (2026) | Venta de ≈80% de la autopista Salamanca-León (≈MXN$8,223 millones); acuerdo con Saavi Energía (≈4,510 MW). No están en los estados 2023–2025. | Parte 1, §2.4 |

### 1.3 El riesgo del activo en una idea

**El riesgo principal es de mercado, por el precio del cobre:** si el cobre baja, bajan las ventas, el EBITDA, las utilidades y la valoración. Es **sistemático**: depende de la economía mundial (China, EE. UU.) y no se elimina diversificando.

| Tipo | Riesgos de GMEXICOB que lo ejemplifican |
|---|---|
| **Sistemático** (no se diversifica) | Precio del cobre · tipo de cambio · inflación y energía · tasas · China, EE. UU. y comercio · cambios en concesiones o regulación |
| **No sistemático** (sí se diversifica) | Interrupciones mineras (huelgas, fallas) · derrames y conflictos comunitarios · ejecución de proyectos · descarrilamientos · ciberseguridad |

**¿Por qué mercado y no crédito?** La deuda bancaria bajó a 0.96 veces el EBITDA, así que la empresa puede pagar. Lo que mueve a la acción es el cobre y las expectativas. Por eso **una empresa solvente puede tener una acción inestable**, y esa frase es el puente hacia la diapositiva 3.

### 1.4 Preguntas probables (diap. 2)

| Pregunta | Respuesta corta |
|---|---|
| ¿El 76.7% es del total de ventas? | No, es de las ventas **mineras**. Cada porcentaje tiene su propio total y no los multiplicamos en la diapositiva. |
| ¿Por qué riesgo de mercado y no de crédito? | La deuda/EBITDA bajó a 0.96x, mientras que la exposición al cobre y las caídas del precio pesan más para la acción. No decimos que los otros riesgos desaparezcan. |
| ¿La diversificación del grupo no reduce el riesgo? | Un poco: transportes e infraestructura son ≈20% de las ventas. Pero el grupo sigue dependiendo sobre todo del cobre. |
| ¿Cómo afecta el tipo de cambio? | ≈91% de las ventas es en dólares y parte de los costos en pesos. Un peso fuerte puede presionar el margen. |
| ¿Las calificaciones de probabilidad e impacto de los riesgos son medidas? | No, son juicio cualitativo del equipo (parte 1, §6). Las partes 2 a 5 las complementan con datos. |

---

## 2. Diapositiva 4: hallazgo 2, la volatilidad cambia

### 2.1 El mensaje en una frase

**"Actualizar la volatilidad ayuda, pero ningún modelo anticipó el 9 de octubre."**

Esto cambió la lectura inicial: antes tratábamos el riesgo como un número fijo (una sola volatilidad, como en el GBM de la parte 3). Al modelarlo vimos que **sube y baja con el tiempo**, que un modelo que se actualiza **reacciona después** del golpe, y que la ventaja entre modelos es mínima.

### 2.2 Guion (~2:45, en cuatro tiempos)

**① Puente desde el drawdown (≈20 s), señalando las barras de volatilidad anual:**
> "La caída de 2022 también se ve en la volatilidad. Por año, la acción se movió entre 33% y 36% anual, pero en 2022 subió a **45.8%**. O sea, el riesgo no es constante: cambia con el tiempo. Por eso probamos modelos que actualizan la volatilidad con la información reciente."

**② La gráfica de octubre (≈60 s), señalando con el puntero:**
> "Comparamos cinco modelos durante 20 sesiones, del 5 al 30 de octubre de 2026. Las barras grises son cuánto se movió la acción cada día y las líneas, lo que cada modelo esperaba: alrededor de 2% diario.
> El **9 de octubre** la acción se movió **4.9%** y **ningún modelo lo anticipó**: todas las líneas quedaron muy abajo. El siguiente día hábil, EWMA subió a **0.02055**: se actualiza **después** del golpe. El 22 pasó lo mismo.
> La línea punteada es el GARCH estático, que casi no se mueve porque no incorpora los datos nuevos."

**③ Los errores (≈60 s), señalando el panel RMSE y luego los botones MAE y QLIKE:**
> "Para medir quién se equivocó menos usamos tres criterios. Con **RMSE**, el menor error es el GARCH estático, pero no se actualiza durante octubre. Entre los que sí se actualizan cada día gana **EWMA: 7.282 contra 7.284 de MA**, una diferencia de 0.002 en unidades de 10⁻⁴, prácticamente un empate.
> Con **MAE** gana MA y con **QLIKE** gana EWMA. **Ningún modelo gana en los tres.**"

**④ Decisión y límite (≈25 s):**
> "Nos quedamos con **EWMA con λ = 0.9685** para el seguimiento diario: es sencillo, se actualiza todos los días y quedó entre los mejores. Pero no decimos que anticipe cada choque: reacciona, no predice. Una estimación diaria sirve para vigilar la acción; para decidir, hay que traducir el riesgo a pérdidas de una cartera, y eso viene ahora."

### 2.3 Cómo se lee la gráfica (para explicarla sin leer)

- **Eje vertical:** volatilidad **diaria** en decimal (0.02 = 2% diario).
- **Barras grises:** |r_t|, el rendimiento absoluto de cada día. Es una referencia **ruidosa** de la volatilidad, no la volatilidad verdadera.
- **Líneas:** la desviación estándar que cada modelo pronosticó para ese día con información hasta el día anterior.
- **Los errores de la derecha están en *varianza* (r_t² contra σ²), y las líneas en *desviación estándar*.** No hay que mezclar unidades.
- En la presentación, pasar el puntero sobre un modelo resalta su línea, y los botones cambian el criterio (RMSE, MAE, QLIKE).

### 2.4 Cifras que debo saber de memoria

| Qué | Valor |
|---|---|
| Volatilidad anual 2021 / **2022** / 2023 / 2024 / 2025 | 36.4% / **45.8%** / 34.1% / 33.2% / 33.9% |
| Curtosis de los rendimientos (normal = 3) | **≈7.9**: colas pesadas, más días extremos de los que da una normal |
| Ventana de evaluación | **20 sesiones**, del 5 al 30 de octubre de 2026 |
| Shocks | **9 oct: |r| = 0.04906** (≈4.9%) · **22 oct: ≈0.048** |
| Reacción de EWMA tras el 9 | sube a **0.02055** el 12 de oct (siguiente día hábil) |
| Reacción tras el 22 | DDEWMA 0.01980 → **0.02319** · GARCH 0.01947 → 0.02202 · EWMA 0.01914 → 0.02095 |
| GARCH estático | casi plano: **0.02013 → 0.02077** en todo octubre |
| **RMSE** (varianza, ×10⁻⁴) | GARCH est. 7.150 · **EWMA 7.282** · MA 7.284 · GARCH 7.318 · DDEWMA 7.409 |
| **MAE** (×10⁻⁴) | **MA 4.812** · EWMA 4.862 · GARCH est. 4.879 · GARCH 4.946 · DDEWMA 5.086 |
| **QLIKE** | **EWMA 176.65** · MA 178.65 · GARCH est. 179.39 · GARCH 184.16 · DDEWMA 191.27 |
| Sesgo frente a \|r_t\| | todos **sobreestiman en 14 de 20 sesiones**, pero quedan **por debajo en los días de shock** |

### 2.5 Los cinco modelos en una línea cada uno

| Modelo | Idea | Parámetro elegido y por qué |
|---|---|---|
| **MA (promedio móvil)** | Promedio de los últimos *m* rendimientos al cuadrado, todos con el mismo peso. | **m = 40**: menor RMSE en la prueba histórica (frente a m = 20). Problema: cuando un día extremo sale de la ventana, la estimación cae de golpe (pasó el 20 de oct). |
| **EWMA** | σ²ₜ = (1−λ)·r²ₜ₋₁ + λ·σ²ₜ₋₁. El dato más reciente pesa más y los viejos se van apagando poco a poco. | **λ = 0.9685**: maximiza la log-verosimilitud normal en el entrenamiento (no se eligió con octubre). Es mayor que el 0.94 de RiskMetrics, así que tiene más memoria. |
| **DDEWMA** | EWMA sobre el **valor absoluto** del rendimiento (centrado y ajustado por ρ ≈ 0.691), no sobre el cuadrado: estima la desviación estándar directamente. | **α ≈ 0.0668**. Es el que más reacciona a los shocks, pero también el de más error en octubre. |
| **GARCH(1,1)** | σ²ₜ = ω + α·ε²ₜ₋₁ + β·σ²ₜ₋₁: separa la **reacción** al shock (α) de la **memoria** (β) y tiene una varianza de largo plazo. | α = 0.0483, β = 0.9382, persistencia **α+β ≈ 0.9865** (los shocks se disipan lento). Se eligió por **BIC** (el AIC prefería GARCH(1,2)). |
| **GARCH estático** | El mismo GARCH, pero proyecta todo octubre desde el 2 de oct sin meter datos nuevos. | Menor RMSE, pero **no sirve para seguimiento diario** porque no se actualiza. |

**Datos de la estimación:** descarga desde el 1 de enero de 2000 hasta el 2 de octubre de 2026 (**6,788 observaciones**), con partición **70/30** (entrenamiento hasta el 27 de agosto de 2018).

### 2.6 Las tres métricas, explicadas sin fórmulas

- **RMSE:** raíz del error cuadrático medio. Castiga mucho los errores grandes; por eso la usamos como criterio principal.
- **MAE:** error absoluto medio. Trata igual a todos los errores, así que pesa menos los días extremos.
- **QLIKE:** compara la razón entre lo observado y lo estimado. Castiga más **subestimar** el riesgo que sobreestimarlo, y por eso es útil en riesgo.

Que cada métrica dé un ganador distinto **es el hallazgo**: el "mejor modelo" depende de qué error te importa más.

### 2.7 Limitación que debo mencionar (lo pide la rúbrica)

> "La comparación es de solo **20 sesiones**, contra una referencia ruidosa (|r_t|), y la ventaja de EWMA sobre MA es mínima. Por eso nuestra elección es **provisional**: no demostramos que EWMA sea mejor en general, solo que en este periodo quedó entre los mejores y es el más práctico para seguir la acción cada día."

Otras limitaciones, por si preguntan:
- Los modelos se calibran con supuesto normal y los rendimientos **no son normales** (curtosis ≈7.9). En días extremos se pueden quedar cortos.
- Los Excel de GARCH usan una media ARMA(2,1) y el Rmd seleccionó ARMA(4,0). Los errores de octubre son de la especificación de los Excel.
- El GARCH estático y los modelos a un paso usan información distinta: no es una comparación de iguales.

### 2.8 Preguntas probables (diap. 4)

| Pregunta | Respuesta corta |
|---|---|
| ¿Por qué EWMA si el GARCH estático tiene menos RMSE? | Queremos algo que se actualice cada día, y entre esos EWMA tiene el menor RMSE. El estático no incorpora los datos nuevos de octubre. |
| ¿Predijeron el 9 de octubre? | No. Todos quedaron por debajo y subieron después. Un modelo de volatilidad reacciona a la información; no adivina el próximo shock. |
| ¿La diferencia entre EWMA y MA es significativa? | No. Son 0.002 × 10⁻⁴; no hicimos prueba estadística. Preferimos EWMA porque sus pesos decaen poco a poco y no salta cuando un dato sale de la ventana. |
| Si la línea queda arriba de la barra, ¿el modelo sobreestima? | No necesariamente: \|r_t\| es una referencia ruidosa. Incluso con un modelo perfecto, \|r_t\| suele quedar por debajo de σ en promedio. |
| ¿Por qué λ = 0.9685 y no 0.94 de RiskMetrics? | Se estimó con los datos de GMEXICOB (máxima verosimilitud en entrenamiento). El 0.94 es una referencia general, y no lo comparamos en octubre. |
| ¿Qué significa λ alto? | Más memoria: el último día pesa solo 3.15% (1−λ), así que la estimación cambia despacio. |
| ¿Por qué no GARCH, si modela la persistencia? | En su versión a un paso no le ganó a EWMA en RMSE ni en QLIKE, y es más complejo. Sí lo valoramos para entender que los shocks se disipan lento (α+β ≈ 0.99). |
| ¿El EWMA es el que usan en el VaR de la cartera? | No. En el VaR de la cartera se usa la covarianza de los últimos 126 días y el histórico. EWMA lo proponemos para vigilar la acción individual. |
| ¿Por qué la volatilidad de 2022 importa aquí? | Conecta con el drawdown: el año de la caída fue también el más volátil (45.8% frente a ≈34%). El riesgo cambia de nivel. |

---

## 3. Diapositiva 9: mi frase personal (≈15 s)

> "Actualizar ayuda, pero ningún modelo anticipó ese movimiento. EWMA subió hasta el día siguiente, por eso lo propongo para **seguir** la acción y no para **pronosticar** cada choque."

Lo que cambió en mi lectura: *antes veía la volatilidad como un número fijo de la acción; ahora la veo como algo que hay que vigilar todos los días y que siempre va un paso atrás del mercado.* (Conviene ajustarla a algo que de verdad me haya cambiado.)

---

## 4. Checklist antes de exponer

- [ ] Decir las dos cifras clave sin leer: **80.1% / 76.7%** (diap. 2) y **4.9% el 9 de oct / 7.282 contra 7.284** (diap. 4).
- [ ] Explicar con mis palabras qué es la volatilidad, qué hace EWMA y por qué RMSE castiga los errores grandes.
- [ ] Mencionar **una limitación** (20 sesiones y una referencia ruidosa) sin que me la pregunten.
- [ ] Cerrar cada diapositiva con la transición: hacia el drawdown en la 2, hacia el riesgo en cartera en la 4.
- [ ] Ensayar la diap. 4 en **≤ 2:45**. Si voy tarde, recortar el párrafo de MAE/QLIKE a "con otros criterios gana otro modelo; ninguno gana en todo".
- [ ] Acordar con el equipo quién abre la diapositiva 3 (ver nota de la sección 0).
- [ ] Practicar los botones de la diap. 4: puntero sobre los modelos y cambio entre RMSE, MAE y QLIKE.

## 5. Glosario mínimo

- **Volatilidad:** qué tanto se mueve el rendimiento alrededor de su promedio (desviación estándar). La diaria se anualiza multiplicándola por √252.
- **Varianza:** la volatilidad al cuadrado. Los modelos la estiman y los errores se miden sobre ella.
- **Shock:** un movimiento grande e inesperado del precio.
- **Pronóstico a un paso:** se estima el día *t* con información hasta *t−1* y se actualiza todos los días.
- **Persistencia (α+β):** cuánto dura el efecto de un shock en la varianza. Cerca de 1 significa que dura mucho.
- **Curtosis:** mide qué tan pesadas son las colas. Mayor que 3 significa más días extremos que en una normal.
- **Riesgo sistemático y no sistemático:** el primero afecta a todo el mercado y no se diversifica; el segundo es propio de la empresa y sí se diversifica.

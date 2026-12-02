# Guion de mi parte: el activo, su riesgo y la volatilidad

Diapositivas **1–2** (activo + matriz de correlación), **4** (volatilidad) y mi frase en la **9**.
Tiempo total: **≈ 4:10** (1:05 + 2:45 + 0:15 + transiciones).

> La matriz añade unos 20 s a la diapositiva 2, que tenía 45 s. Hay que tomarlos del minuto de margen del equipo o recortar la diapositiva 4 a 2:25 (ver la versión corta del bloque ③).

---

# Parte A. Guion completo

Lo que está entre **[corchetes]** es acción o lo que hay que señalar, no se dice.

## Diapositivas 1–2. El activo y su riesgo (≈ 1:05)

**[Portada]**

> Buenas tardes, somos Gibrán, Carlos, Pablo y Carlos. Hoy vamos a responder una pregunta concreta: cuánto riesgo aporta la acción de Grupo México a una cartera y con qué peso la incluiríamos.

**[Pasar a la diapositiva 2 y señalar la barra de arriba]**

> Grupo México tiene tres negocios: minería, transporte ferroviario e infraestructura. Pero el que manda es la minería: en 2025 fue el **80.1%** de sus ventas.

**[Señalar la barra de abajo]**

> Y de lo que vende la minería, el **76.7%** es cobre. Cada porcentaje tiene su propio total, pero el mensaje es claro: esta empresa vive del cobre.

**[Mostrar la matriz de correlación]**

> Eso también se ve en el mercado. Esta matriz mide qué tanto se mueven juntos los rendimientos: 1 es moverse igual y 0 es no tener relación. Comparamos nuestra acción con un ETF de mineras de cobre y con Southern Copper, que es la minera que controla Grupo México.

**[Señalar la esquina COPX–SCCO, el 0.87]**

> Southern Copper y el ETF del cobre se mueven casi igual: **0.87**. Una minera pura sigue al cobre muy de cerca.

**[Señalar la fila del centro, GMEXICOB]**

> Grupo México tiene **0.59** con los dos. Se mueve con el cobre, pero no al cien por ciento, aunque Southern Copper es su propia subsidiaria. La diferencia la explican sus otros negocios, transporte e infraestructura, y que cotiza en pesos.

**[Cierre de la diapositiva]**

> Entonces su riesgo principal es de mercado, el precio del cobre, aunque la empresa esté sana financieramente. Lo seguimos en cuatro pasos: pérdidas profundas, volatilidad que cambia, riesgo en cartera y peso de la acción. Empezamos por cuánto puede caer.

**[Paso la palabra para la diapositiva 3]**

---

## Diapositiva 4. La volatilidad cambia (≈ 2:45)

### ① Puente desde el drawdown (≈ 20 s)

**[Señalar las barras de volatilidad anual]**

> La caída de 2022 también se ve en la volatilidad. Normalmente la acción se mueve entre 33% y 36% al año, pero en 2022 subió a **45.8%**. Es decir, el riesgo no es un número fijo: cambia con el tiempo. Por eso probamos modelos que actualizan la volatilidad con la información más reciente.

### ② La gráfica de octubre (≈ 60 s)

**[Señalar la gráfica principal]**

> Comparamos cinco modelos durante 20 sesiones, del 5 al 30 de octubre de 2026. Las barras grises son cuánto se movió la acción cada día y las líneas, lo que cada modelo esperaba: alrededor de 2% diario.

**[Señalar la barra del 9 de octubre]**

> El 9 de octubre la acción se movió **4.9%**, más del doble de lo esperado, y **ningún modelo lo anticipó**.

**[Señalar el salto de las líneas después del 9]**

> Al siguiente día hábil, EWMA subió a 0.0206. O sea, el modelo se actualiza **después** del golpe, no antes. El 22 de octubre pasó exactamente lo mismo.

**[Señalar la línea punteada]**

> Esta línea plana es el GARCH estático. Casi no se mueve porque no incorpora los datos nuevos.

### ③ Los errores (≈ 60 s)

**[Señalar el panel de RMSE]**

> Para saber quién se equivocó menos usamos tres criterios. El principal es el RMSE, que castiga más los errores grandes. El menor error lo tiene el GARCH estático, pero no se actualiza durante el mes. Entre los que sí se actualizan cada día gana **EWMA: 7.282 contra 7.284 de MA**, prácticamente un empate.

**[Hacer clic en MAE y luego en QLIKE]**

> Si cambiamos el criterio, cambia el ganador: con el error absoluto gana MA y con QLIKE, que castiga más subestimar el riesgo, gana EWMA. **Ningún modelo gana en los tres.**

*Versión corta, si voy tarde:* "Con otros criterios gana otro modelo; ninguno gana en todo."

### ④ Decisión, limitación y transición (≈ 25 s)

> Nos quedamos con **EWMA con lambda de 0.9685** para dar seguimiento diario: es sencillo, se actualiza todos los días y quedó entre los mejores. Pero tiene un límite: evaluamos solo 20 sesiones y la ventaja sobre MA es mínima, así que es una elección provisional. Y sobre todo, **reacciona, no predice**.
>
> Una estimación diaria sirve para vigilar la acción, pero para decidir necesitamos traducir ese riesgo a pérdidas de una cartera.

**[Paso la palabra para la diapositiva 5]**

---

## Diapositiva 9. Mi frase (≈ 15 s)

> Lo que aprendí es que actualizar la volatilidad ayuda, pero ningún modelo anticipó el movimiento del 9 de octubre. EWMA subió hasta el día siguiente. Por eso lo propongo para **seguir** la acción, no para **pronosticar** cada choque.

---
---

# Parte B. Puntos que debo saber (sin leer)

## 1. El activo

- **Qué es:** controladora mexicana (1999) con 3 divisiones:
  - **Minería** (AMC): Southern Copper, Minera México, ASARCO.
  - **Transportes** (GMXT): Ferromex, Ferrosur, Florida East Coast.
  - **Infraestructura** (MPD): energía, construcción, perforación.
- **Ventas 2025:** US$18,176.7 millones.
  - Minería: **80.1%** del total.
  - Cobre: **76.7% de la minería** (no del total; no multiplicar).
  - Transporte + infraestructura: ≈20%.
- **≈91% de las ventas en dólares** y costos parcialmente en pesos: hay riesgo cambiario.
- **Deuda bancaria/EBITDA:** 1.24x (2023) → **0.96x** (2025): empresa solvente.
- Opera en México, Perú, EE. UU. y España; ≈31,000 empleados.
- Compite con BHP, Codelco, Freeport y Glencore.

## 2. Su riesgo

- **Principal: de mercado, por el precio del cobre.** Si baja el cobre, bajan las ventas, el EBITDA, las utilidades y la valoración.
- Es **sistemático**: depende de la economía global (China, EE. UU.) y no se elimina diversificando.
- Otros sistemáticos: tipo de cambio, inflación, tasas, regulación y concesiones.
- No sistemáticos (sí se diversifican): huelgas, fallas, derrames, conflictos comunitarios, proyectos, descarrilamientos.
- **Idea puente:** solvente ≠ acción estable. Por eso el riesgo es de mercado, no de crédito.

## 3. Matriz de correlación

- **Qué mide:** si los **rendimientos** se mueven juntos (−1 a 1). La diagonal = 1 no se comenta.
- **Matriz de 3×3**, en el orden COPX, GMEXICOB y SCCO:
  - **COPX:** ETF de mineras de cobre, el "termómetro del cobre".
  - **GMEXICOB.MX:** nuestra acción (fila y columna del centro).
  - **SCCO:** Southern Copper, **controlada por Grupo México**.
- **Lectura, en este orden:**
  1. Esquinas COPX–SCCO = **0.87** (rojo oscuro): una minera pura sigue al cobre muy de cerca.
  2. Fila del centro, GMEXICOB = **0.59** con los dos (salmón): sí se mueve con el cobre, pero menos.
- **Mensaje:** se mueve con el cobre, pero no al 100%.
- **Lo más fuerte del argumento:** SCCO es *su* subsidiaria y aun así la correlación es solo 0.59.
- **¿Por qué no más alto?** Por los otros negocios (≈20%), el tipo de cambio (cotiza en pesos) y mercados distintos.
- **¿Por qué no aparece Freeport (FCX)?** Decía lo mismo que COPX (0.86 con el ETF; 0.51 con GMEXICOB). La quitamos para simplificar.
- **Dato extra:** 0.59² ≈ 0.35, así que un tercio de su movimiento va de la mano con el cobre.
- **Correlación ≠ causalidad.** La causa la da el negocio (80.1% / 76.7%).
- **Para la cartera:** combinarla con otras mineras diversifica poco; con otros sectores sí (WALMEX: **−0.157**).
- ⚠️ **No viene de los Rmd.** Debo saber el **periodo** y confirmar que son **rendimientos diarios**.

## 4. Volatilidad: la idea central

- **El riesgo cambia con el tiempo:** volatilidad anual 2021–2025 ≈ 33–36%, pero **2022 = 45.8%** (el año de la caída).
- Los rendimientos **no son normales**: curtosis ≈ **7.9** (normal = 3), es decir, más días extremos.
- **Mensaje:** actualizar ayuda, pero **ningún modelo anticipó el 9 de octubre**. Los modelos reaccionan, no predicen.

## 5. La gráfica de octubre

- **20 sesiones**, del 5 al 30 de octubre de 2026.
- **Barras grises:** |r_t|, lo que se movió la acción (una referencia ruidosa).
- **Líneas:** la volatilidad esperada por cada modelo, ≈ **0.02** (2% diario).
- **9 oct:** movimiento de **0.049 (4.9%)**; todos los modelos quedaron abajo.
- **12 oct:** EWMA sube a **0.0206**, ya **después** del golpe.
- **22 oct:** se repite. DDEWMA es el que más reacciona (0.0198 → 0.0232).
- **GARCH estático:** casi plano (0.0201 → 0.0208) porque no se actualiza.
- Las líneas están en **desviación estándar** y los errores en **varianza**: no mezclar.

## 6. Los modelos

- **MA (m = 40):** promedio de los últimos 40 días, todos con el mismo peso. Salta cuando sale un dato extremo de la ventana.
- **EWMA (λ = 0.9685):** el dato reciente pesa más y los viejos se apagan poco a poco.
  - El último día pesa **3.15%** (1 − λ).
  - λ por **máxima verosimilitud** en entrenamiento; es mayor que el 0.94 de RiskMetrics, así que tiene más memoria.
- **DDEWMA:** usa el valor absoluto en vez del cuadrado. Es el que más reacciona y el de más error.
- **GARCH(1,1):** α = 0.048 (reacción) y β = 0.938 (memoria). Persistencia ≈ **0.99**: los shocks duran. Elegido por BIC.
- **GARCH estático:** proyecta desde el 2 de octubre sin datos nuevos.
- **Datos:** 2000 → 2 oct 2026, **6,788 obs.**, partición 70/30.

## 7. Las métricas

- **RMSE:** castiga los errores grandes; es el criterio principal.
  - GARCH est. **7.150** · **EWMA 7.282** · MA 7.284 · GARCH 7.318 · DDEWMA 7.409 (×10⁻⁴).
- **MAE:** todos los errores pesan igual. Gana **MA (4.812)**.
- **QLIKE:** castiga más subestimar el riesgo. Gana **EWMA (176.65)**.
- **Ningún modelo gana en los tres.**

## 8. Decisión y limitación

- **Elegimos EWMA** para el seguimiento diario: sencillo, se actualiza y quedó entre los mejores.
- **Limitación (decirla sin que pregunten):** solo **20 sesiones**, una referencia ruidosa y una ventaja **mínima** sobre MA. La elección es **provisional**.
- EWMA **no** se usa en el VaR de la cartera (ahí van la covarianza de 126 días y el histórico).
- **Conexión con la conclusión:** EWMA es la herramienta de seguimiento que propone la diapositiva 8, pero como no anticipa, la decisión exige poder **aguantar una caída**.

## 9. Respuestas rápidas

- **¿Por qué no el GARCH estático, si tiene menos error?** No se actualiza, y yo quiero seguir la acción día a día.
- **¿Predijeron el 9 de octubre?** No. Todos quedaron abajo y subieron después.
- **¿EWMA y MA son distintos?** Prácticamente empatan. Preferimos EWMA porque no salta cuando un dato sale de la ventana.
- **¿Línea arriba de la barra = sobreestimar?** No necesariamente: |r_t| es ruidoso.
- **¿Por qué 0.9685 y no 0.94?** Se estimó con los datos de GMEXICOB; el 0.94 es una referencia general.
- **¿Por qué solo 0.59 con Southern Copper?** Por los otros negocios, el tipo de cambio y mercados distintos.

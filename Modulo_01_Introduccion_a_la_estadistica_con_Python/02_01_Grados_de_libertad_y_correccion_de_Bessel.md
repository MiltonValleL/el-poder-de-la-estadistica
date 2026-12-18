# Grados de Libertad y Corrección de Bessel (*¿por qué dividimos entre n − 1?*)

**El poder de la estadística · Google | Módulo 1 · Estadística descriptiva | Milton Valle Lora**

<br>

- [Volver al índice del módulo](./README.md)

- [Volver a Medidas de dispersión](./02_Medidas_de_dispersion.md)

<br>

🟣 **Lectura complementaria · Ampliación del apartado 4.2 — Varianza**

> Tres mediciones dieron 8, 10 y 12. Para calcular la media dividimos entre 3. ¿Por qué, unos pasos después, dividimos entre 2 si seguimos usando las tres mediciones?

<br>

---

## 01 — Introducción y contexto

Imagina que tienes tres tarjetas con los números **8, 10 y 12**. Su media es 10. Escribe en el reverso de cada tarjeta cuánto le falta o le sobra respecto de la media.

<br>

| Tarjeta | Valor | Diferencia con respecto a 10 | Diferencia al cuadrado |
|---|---:|---:|---:|
| Primera | 8 | −2 | 4 |
| Segunda | 10 | 0 | 0 |
| Tercera | 12 | +2 | 4 |
| **Suma** | **30** | **0** | **8** |

La última columna suma **8**. A partir de aquí podemos seguir dos caminos distintos.

<br>

| ¿Qué queremos saber? | Varianza | Desviación estándar |
|---|---:|---:|
| ¿Cuánta dispersión hay en estas tres tarjetas, consideradas como el conjunto completo? | $\large 8/3\approx 2{,}67$ | $\large \sqrt{8/3}\approx 1{,}63$ |
| ¿Qué varianza estimamos para el proceso del que obtuvimos estas tres mediciones independientes? | $\large 8/2=4$ | $\large \sqrt{4}=2$ |

En el segundo caso, desconocemos la media del proceso y la estimamos con las tres mediciones. Aquí entra en juego la **corrección de Bessel**.

> [!IMPORTANT]
> **El orden de las operaciones importa.** Dividimos la **suma de las desviaciones al cuadrado** entre $\large n-1$ para calcular la varianza muestral. Después extraemos la raíz cuadrada para obtener la desviación estándar muestral. Las tres tarjetas siguen en el cálculo.

<br>

---

## 02 — Objetivos de aprendizaje

- **Reconstruir** una desviación oculta usando las demás.

- **Explicar** por qué al centrar los datos en su propia media se subestima la varianza poblacional si se divide entre el tamaño de la muestra.

- **Elegir** el divisor según el objetivo del análisis.

- **Comprobar** la corrección de Bessel con nueve muestras y una calculadora.

<br>

---

## 03 — Conocimientos previos

- Una **población** es el conjunto o proceso que quieres conocer.

- Una **muestra** reúne las observaciones que tienes disponibles.

- Un **parámetro** describe la población.

- Un **estimador** es una regla que usa los datos de una muestra para aproximar un parámetro desconocido.

<br>

| Símbolo | Qué representa |
|---|---|
| $\large n$ | Número de observaciones de la muestra |
| $\large x_i$ | Una observación individual |
| $\large \mu$ | Media de la población |
| $\large \bar{x}$ | Media de la muestra |
| $\large \sigma^2$ | Varianza de la población que queremos estimar |
| $\large s^2$ | Varianza muestral corregida |
| $\large s$ | Desviación estándar muestral |
| $\large \sum$ | Instrucción de sumar los términos indicados |

- **¿Qué significa «en promedio»?** Imagina repetir el experimento muchas veces bajo las mismas condiciones. Cada vez recoges una muestra nueva del mismo tamaño y calculas una varianza. Si el promedio teórico de esas estimaciones coincide con la varianza poblacional, decimos que el estimador es **insesgado**. Una estimación individual aún puede quedar por encima o por debajo.

- En esta lectura suponemos que las observaciones se obtienen **independientemente de la misma distribución**, que tiene varianza finita. Para usar la corrección hacen falta al menos dos observaciones. Los datos pueden seguir distribuciones muy distintas de la normal.

<br>

---

## 04 — Fundamentos conceptuales

### 4.1 — El juego de la tarjeta oculta

Vuelve a las tres tarjetas y colócalas con el reverso hacia arriba. Ves **−2**, **0** y una tarjeta tapada. Sabes que esos números son desviaciones respecto de la media del grupo.

**¿Puedes descubrir el número oculto sin mirar el frente?**

<br>

<details>
<summary>🟢 <strong>Descubrir la tercera desviación</strong></summary>

> La suma de las tres desviaciones debe ser cero. Si llamamos $\large d$ al valor oculto, tenemos
>
> $\displaystyle -2 + 0 + d = 0 \quad\Longrightarrow\quad \boxed{d = +2}$
>
> Si la tarjeta oculta fuera la primera, también podrías deducirla a partir de las otras dos. La restricción afecta al conjunto entero.

</details>

<br><br>

¿Por qué tienen que sumar cero? Para calcular cada desviación restamos 10 una vez. Entre las tres restamos exactamente la suma original.

$$
(8-10)+(10-10)+(12-10)=30-3(10)=0
$$

Con cualquier muestra sucede lo mismo. La suma de los datos es $\large n\bar{x}$. Al restar la media $\large n$ veces, se cancela esa cantidad.

$$
\sum_{i=1}^{n}(x_i-\bar{x})=\sum_{i=1}^{n}x_i-n\bar{x}=0
$$

<br>

### 4.2 — ¿Qué significa tener dos grados de libertad?

Imagina que debes repartir exactamente 100 bolivianos entre tres sobres. Si pones 20 en el primero y 35 en el segundo, el tercero debe contener 45. Puedes cambiar el reparto, pero el total siempre debe ser 100.

En las tarjetas, el total que debemos respetar es **cero**. Una vez fijadas dos desviaciones, la tercera queda determinada. A cada cantidad que podemos elegir antes de que la restricción determine el resto la llamamos, en este ejemplo, un **grado de libertad**.

<br>

| Desviaciones conocidas | La última debe valer | Grados de libertad |
|---|---:|---:|
| −3 | +3 | 1 de 2 |
| −2, 0 | +2 | 2 de 3 |
| −4, +1, +2 | +1 | 3 de 4 |
| −6, −1, +2, +3 | +2 | 4 de 5 |

$$\LARGE
\boxed{\text{Grados de libertad}=n-1}
$$

> [!TIP]
> **Prueba con una sola tarjeta.** Si sale 8, su propia media siempre será 8 y su desviación será cero. Lo mismo ocurriría si saliera 500. Con un único dato y una media desconocida, no podemos deducir que el proceso carezca de variación. En este caso $\large n-1=0$ y la varianza muestral corregida queda indefinida.

Las mediciones originales pueden ser independientes. La relación aparece al **restarles la misma media calculada a partir de ellas**. Todavía queda una pregunta. ¿Por qué esa restricción afecta la cantidad que debemos usar como divisor?

<br>

### 4.3 — La media que elegimos cambia la dispersión que vemos

Tomemos otra vez 8, 10 y 12. Probemos distintos centros sin modificar los datos. En cada columna calculamos la distancia al cuadrado respecto del centro elegido.

<br>

| Dato | Centro 8 | Centro 9 | Centro 10 | Centro 11 | Centro 12 |
|---|---:|---:|---:|---:|---:|
| 8 | 0 | 1 | 4 | 9 | 16 |
| 10 | 4 | 1 | 0 | 1 | 4 |
| 12 | 16 | 9 | 4 | 1 | 0 |
| **Suma de cuadrados** | **20** | **11** | **8** | **11** | **20** |

La suma más pequeña aparece en **10**, la media de la muestra. Prueba a mover el centro una unidad a la derecha o a la izquierda. La suma pasa de 8 a 11. Si lo mueves dos unidades, sube a 20.

Esta propiedad se cumple para cualquier conjunto de números. **La media de la muestra es el centro que deja la menor suma posible de desviaciones al cuadrado.** Si la verdadera media del proceso fuera 12, medir alrededor de 10 daría 8 en lugar de 20.

Aquí está el origen del sesgo. Cada muestra coloca su centro justo donde sus propios datos parecen menos dispersos según este criterio. Al repetir el procedimiento y dividir siempre entre $\large n$, el resultado tiende a quedar corto.

<br>

### 4.4 — ¿Por qué la corrección exacta es restar uno?

Llamemos $\large Q$ a la suma de las desviaciones al cuadrado alrededor de la media muestral. En el ejemplo de las tarjetas, $\large Q=8$.

Imagina ahora muchas muestras independientes de tamaño 3. Para facilitar las cuentas, supongamos que el proceso tiene una varianza de **9**. Las cifras de la tabla son **promedios teóricos de muchas muestras**, independientes del ejemplo de las tarjetas.

<br>

| Paso | Qué ocurre en promedio | Resultado |
|---|---|---:|
| 1 | Cada medición aporta 9 al medir su diferencia al cuadrado respecto de la media verdadera. | $\large 3\times9=27$ |
| 2 | La media de tres observaciones independientes tiene una varianza tres veces menor. | $\large 9/3=3$ |
| 3 | Al centrar las tres observaciones en su propia media, la suma de cuadrados disminuye en promedio en tres veces esa cantidad. | $\large 3\times3=9$ |
| 4 | Queda la suma de cuadrados alrededor de la media muestral. | $\large 27-9=18$ |
| 5 | Para recuperar 9 a partir de 18 dividimos entre 2. | $\large 18/2=9$ |

**La clave del paso 3** se ve en la tabla anterior. Al cambiar el centro de 12 a 10, la suma bajó de 20 a 8. La reducción fue exactamente **12**, es decir, tres observaciones multiplicadas por el desplazamiento al cuadrado, $\large 3(12-10)^2$. Esta relación se cumple para cualquier tamaño de muestra.

Con $\large n$ observaciones, la reducción media equivale a **una varianza poblacional**. Si al principio esperábamos $\large n$ veces la varianza, ahora quedan $\large n-1$ veces la varianza. Por eso usamos

$$\LARGE
\boxed{s^2=\frac{Q}{n-1}}
\qquad
\boxed{s=\sqrt{\frac{Q}{n-1}}}
$$

<details>
<summary>📐 <strong>Demostración opcional · De dónde sale exactamente esa reducción</strong></summary>

La letra $\large E$ indica el valor esperado, el promedio teórico al repetir el muestreo. Usamos $\large X_i$ y $\large \bar X$ en mayúsculas porque los datos y su media cambian con cada muestra.

**Primero**, descomponemos la separación de cada dato respecto de la media verdadera.

$\displaystyle X_i-\mu=(X_i-\bar X)+(\bar X-\mu)$

Al elevar al cuadrado y sumar, el término cruzado se anula porque contiene la suma de las desviaciones respecto de la media muestral, que vale cero. Queda

$\displaystyle \sum_{i=1}^{n}(X_i-\mu)^2=Q+n(\bar X-\mu)^2$

**Segundo**, cada término de la izquierda tiene esperanza $\large \sigma^2$ por definición de varianza. La suma tiene esperanza $\large n\sigma^2$.

**Tercero**, la media muestral tiene esperanza $\large \mu$. Por independencia, al sumar las observaciones se suman sus varianzas. Al dividir la suma de datos por $\large n$, su varianza se divide por $\large n^2$.

$\displaystyle E[(\bar X-\mu)^2]=\operatorname{Var}(\bar X) =\frac{n\sigma^2}{n^2}=\frac{\sigma^2}{n}$

**Por último**, sustituimos en la primera igualdad y despejamos.

$\displaystyle E[Q]=n\sigma^2-n\frac{\sigma^2}{n}=(n-1)\sigma^2$

Por tanto, para $\large n>1$,

$\displaystyle E\!\left[\frac{Q}{n}\right]=\frac{n-1}{n}\sigma^2 \qquad E\!\left[\frac{Q}{n-1}\right]=\sigma^2$

La primera fórmula permite cuantificar el sesgo. Con $\large n=3$, dividir por 3 produce en promedio dos tercios de la varianza real. Con $\large n=100$, produce el 99 %.

</details>

<br>

---

## 05 — ¿Qué divisor conviene elegir y por qué?

Antes de mirar el tamaño de la lista, identifica **qué quieres medir** y **de dónde procede la media**.

```mermaid
flowchart TD
    A{"¿Qué quieres calcular?"}
    A -->|"Dispersión del conjunto observado"| B["Usa la media de la lista y divide entre el número de datos"]
    A -->|"Estimar la varianza de un proceso"| C{"¿Conoces la media verdadera?"}
    C -->|"Sí, es un valor conocido"| D["Calcula las diferencias respecto de μ y divide entre n"]
    C -->|"La estimo con estos datos"| E{"¿Tienes al menos dos observaciones?"}
    E -->|"Sí"| F["Calcula las diferencias respecto de la media muestral y divide entre n − 1"]
    E -->|"No"| G["Necesitas más observaciones"]
```

En todos los caminos que permiten calcular la varianza, **eleva las diferencias al cuadrado y súmalas antes de dividir**. El diagrama supone el muestreo independiente descrito al inicio.

**Un detalle importante.** Conocer un valor objetivo, como los 50 ms especificados para un relé, es distinto de conocer su media real. Las diferencias respecto de un objetivo pueden incluir tanto variación aleatoria como un desplazamiento sistemático del equipo.

<br>

### 5.1 — ¿Cuánto cambia la corrección con el tamaño de la muestra?

Para pasar de $\large Q/n$ a $\large Q/(n-1)$ multiplicamos la primera varianza por $\large n/(n-1)$. El porcentaje de aumento usa como referencia el cálculo inicial. El sesgo porcentual usa como referencia la varianza verdadera, supuesta positiva.

<br>

| Tamaño de muestra | Porcentaje de la varianza real que recupera $\large Q/n$ en promedio | Factor de corrección | Aumento sobre $\large Q/n$ si $\large Q>0$ |
|---:|---:|---:|---:|
| 2 | 50 % | 2 | 100 % |
| 3 | 66,67 % | 1,5 | 50 % |
| 5 | 80 % | 1,25 | 25 % |
| 10 | 90 % | 1,1111 | 11,11 % |
| 100 | 99 % | 1,0101 | 1,01 % |

Por ejemplo, si una cantidad baja de 100 a 50, pierde el 50 %. Para pasar de 50 a 100 tiene que aumentar el 100 %. Por eso los porcentajes de la primera fila son compatibles.

<br>

---

## 06 — Ejemplo resuelto · Las nueve muestras posibles

Vamos a comprobar la corrección sin depender del álgebra. Imagina una bolsa con tres fichas marcadas **2, 4 y 6**. Cada ficha tiene la misma probabilidad de salir.

<br>

### 6.1 — Primero averiguamos la respuesta verdadera

Como conocemos todas las fichas, podemos calcular la media y la varianza de la población completa.

$$\LARGE
\mu=\frac{2+4+6}{3}=4
$$

$$\LARGE
\sigma^2=\frac{(2-4)^2+(4-4)^2+(6-4)^2}{3}
=\frac{8}{3}\approx 2{,}67
$$

Ese **2,67** es el valor que queremos recuperar en promedio. Lo conocemos únicamente porque diseñamos este experimento.

<br>

### 6.2 — Simulamos el trabajo de quien solo observa dos fichas

Saca una ficha, anota el valor, **devuélvela a la bolsa**, mezcla y saca otra. Esto se llama **muestreo con reemplazo**. Puedes obtener dos veces el mismo valor. También distinguimos el orden de extracción. Los pares (2, 4) y (4, 2) son resultados diferentes con la misma varianza.

Hay tres posibilidades en la primera extracción y tres en la segunda. Cada uno de los nueve pares tiene probabilidad $\large 1/9$.

**Resolvamos una fila juntos.** Si sale (2, 4), la media de esa muestra es 3. Las desviaciones son −1 y +1.

- Sus cuadrados suman $\large Q=1+1=2$.

- Con el divisor $\large n=2$, obtenemos $\large 2/2=1$.

- Con el divisor $\large n-1=1$, obtenemos $\large 2/1=2$.

Ahora calcula la fila (2, 6) antes de seguir. ¿Qué ocurre cuando salen las fichas más alejadas?

<br>

### 6.3 — Comparamos los dos métodos en las mismas nueve muestras

<br>

| Muestra | Media | Suma de cuadrados $\large Q$ | $\large Q/n$ | $\large Q/(n-1)$ |
|---|---:|---:|---:|---:|
| (2, 2) | 2 | 0 | 0 | 0 |
| (2, 4) | 3 | 2 | 1 | 2 |
| (2, 6) | 4 | 8 | 4 | 8 |
| (4, 2) | 3 | 2 | 1 | 2 |
| (4, 4) | 4 | 0 | 0 | 0 |
| (4, 6) | 5 | 2 | 1 | 2 |
| (6, 2) | 4 | 8 | 4 | 8 |
| (6, 4) | 5 | 2 | 1 | 2 |
| (6, 6) | 6 | 0 | 0 | 0 |
| **Suma** | — | **24** | **12** | **24** |
| **Promedio** | — | **24/9** | **12/9 ≈ 1,33** | **24/9 ≈ 2,67** |

**¿Por qué dividimos ahora entre 9?** Estamos promediando los nueve resultados posibles del experimento, todos igualmente probables. El cálculo de cada varianza muestral ya se hizo dentro de su fila.

> [!IMPORTANT]
> **Ninguna de las nueve estimaciones corregidas es 2,67.** Solo aparecen 0, 2 y 8. Sin embargo, su promedio es exactamente $\large 8/3$, la varianza de la población. Esto es lo que significa que la corrección elimina el sesgo de la varianza.

<br>

### 6.4 — ¿La desviación estándar también queda sin sesgo?

Aprovechemos los mismos resultados. La desviación estándar verdadera es $\sigma=\sqrt{8/3}\approx 1{,}633$. Para calcular la desviación estándar de cada muestra tomamos la raíz de su varianza corregida.

<br>

| Varianza corregida | Número de muestras | Desviación estándar de cada una |
|---:|---:|---:|
| 0 | 3 | 0 |
| 2 | 4 | $\large \sqrt{2}\approx 1{,}414$ |
| 8 | 2 | $\large \sqrt{8}\approx 2{,}828$ |

El promedio de las nueve desviaciones estándar es

$$
\frac{3(0)+4\sqrt{2}+2\sqrt{8}}{9}
=\frac{8\sqrt{2}}{9}\approx 1{,}257
$$

**1,257** es menor que **1,633**. Promediar las raíces y extraer la raíz del promedio son operaciones distintas. La corrección de Bessel elimina el sesgo de la **varianza** bajo los supuestos indicados. La desviación estándar calculada con esa varianza puede seguir subestimando la desviación poblacional en promedio, especialmente con muestras pequeñas.

<br>

---

## 07 — Cálculo con Python · Comprobación opcional

<details>
<summary>🔵 <strong>Reproducir las nueve muestras con la biblioteca estándar de Python</strong></summary>

```python
from itertools import product
from math import isclose
from statistics import mean, pvariance, variance, pstdev, stdev

poblacion = [2, 4, 6]
pares = list(product(poblacion, repeat=2))

sin_corregir = [pvariance(par) for par in pares]
corregidas = [variance(par) for par in pares]
desviaciones = [stdev(par) for par in pares]

for par, v, s2 in zip(pares, sin_corregir, corregidas):
    print(par, v, s2)

print(f"Varianza verdadera: {pvariance(poblacion):.4f}")
print(f"Promedio con n: {mean(sin_corregir):.4f}")
print(f"Promedio con n − 1: {mean(corregidas):.4f}")
print(f"Desviación verdadera: {pstdev(poblacion):.4f}")
print(f"Promedio de desviaciones: {mean(desviaciones):.4f}")

assert len(pares) == 9
assert isclose(mean(corregidas), pvariance(poblacion))
assert isclose(mean(sin_corregir), pvariance(poblacion) / 2)
```

**Últimas cinco líneas de la salida**

```text
Varianza verdadera: 2.6667
Promedio con n: 1.3333
Promedio con n − 1: 2.6667
Desviación verdadera: 1.6330
Promedio de desviaciones: 1.2571
```

`product` genera los pares ordenados con repetición. El resultado es reproducible porque recorremos todas las posibilidades. `pvariance` divide entre el número de datos y `variance` divide entre ese número menos uno.

</details>

<br>

<details>
<summary>🔵 <strong>Comparar los dos divisores con NumPy y el parámetro ddof</strong></summary>

En estas funciones el divisor se calcula como $\large n-\mathrm{ddof}$. Con `ddof=1` descontamos el grado de libertad asociado a estimar la media con los mismos datos.

```python
import numpy as np

datos = np.array([8, 10, 12])

for ajuste in (0, 1):
    varianza = np.var(datos, ddof=ajuste)
    desviacion = np.std(datos, ddof=ajuste)
    print(f"ddof={ajuste} | Varianza {varianza:.4f} | Desviación {desviacion:.4f}")
```

```text
ddof=0 | Varianza 2.6667 | Desviación 1.6330
ddof=1 | Varianza 4.0000 | Desviación 2.0000
```

`np.std` ya incorpora la división dentro de la raíz cuadrada. Dividir otra vez el resultado aplicaría una operación adicional incorrecta.

</details>

<br><br>

---

## 08 — Aplicaciones prácticas · Tiempo de operación de un relé

**Ejemplo complementario**

En cinco ensayos realizados bajo condiciones comparables, un relé registró tiempos de **48, 49, 50, 51 y 52 ms**.

- La `media` es **50 ms**.

- Las desviaciones son −2, −1, 0, +1 y +2 ms.

- Sus cuadrados suman **10 ms²**.

<br>

| Pregunta del informe | Cálculo | Interpretación |
|---|---|---|
| ¿Cuánto variaron los cinco registros de esta sesión? | $\large \sqrt{10/5}\approx 1{,}41$ ms | Dispersión descriptiva de los cinco resultados. |
| ¿Cómo estimamos la variabilidad del proceso en futuras repeticiones bajo las mismas condiciones? | $\large \sqrt{10/4}\approx 1{,}58$ ms | Desviación estándar muestral basada en la varianza corregida. |

- Antes de usar la segunda interpretación, revisa si los ensayos pueden considerarse independientes y comparables.

- Los tiempos aparecen en orden ascendente. Si ese fue también el orden de ejecución, convendría investigar una posible tendencia, por ejemplo, un cambio de temperatura del equipo. Si solo se ordenaron para presentar la tabla, la secuencia ascendente no aporta evidencia de una tendencia temporal.

- **La corrección de Bessel no corrige el diseño del experimento.** No elimina la dependencia entre ensayos ni compensa un instrumento mal calibrado.

<br>

---

## 09 — Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| `Si divido entre 2, descarto una de las tres mediciones` | Incluye los tres cuadrados en la suma. El divisor refleja la restricción entre las desviaciones. |
| `Toda muestra exige dividir entre n − 1` | Identifica primero el objetivo y el centro utilizado. Para describir la lista completa puedes usar $\large n$. |
| `La desviación estándar se divide entre n − 1` | Divide la suma de cuadrados y luego extrae la raíz. Con las tarjetas, $\large \sqrt{8/2}=2$, mientras que $\large \sqrt{8}/2\approx 1{,}41$. |
| `Una sola observación demuestra que la varianza del proceso es cero` | Para estimarla alrededor de una media desconocida necesitas al menos dos observaciones. |
| `Insesgado significa que mi estimación siempre estará cerca del valor real` | Recuerda el par (2, 6). Su varianza corregida es 8, aunque la poblacional es aproximadamente 2,67. |
| `La corrección garantiza una desviación estándar insesgada` | Distingue la varianza de su raíz cuadrada. Revisa los dos promedios del apartado 6.4. |

<br>

---

## 10 — Ideas clave y repaso activo

- `Media estimada` → una restricción entre las desviaciones

- `Varianza muestral corregida` → suma de cuadrados dividida entre $\large n-1$

- `Desviación estándar muestral` → raíz de la varianza, expresada en las unidades originales

---

Si puedes explicar por qué el último reverso de las tarjetas está determinado y por qué el promedio de las nueve varianzas corregidas coincide con el valor verdadero, ya tienes las dos piezas centrales del razonamiento.

1. Cuatro desviaciones respecto de la media muestral son −5, +2, +1 y una desconocida. ¿Cuál falta? ¿Cuántos grados de libertad hay?

2. Una muestra independiente contiene **6, 8, 10 y 12**. Calcula la media, la suma de cuadrados, la varianza corregida y la desviación estándar muestral. ¿Qué desviación estándar obtendrías al describir únicamente esos cuatro datos?

3. Una compañera afirma que la corrección falló porque en la bolsa obtuvo el par (2, 2) y estimó una varianza de cero. ¿Cómo responderías? ¿Qué cambiaría si conociera la media verdadera de 4 y calculara las diferencias respecto de ella?

<br>

<details>
<summary>🟢 <strong>Comprobar respuestas y razonamiento</strong></summary>

1. Las tres desviaciones visibles suman −2. La cuarta debe valer **+2** para que el total sea cero. Hay **3 grados de libertad** porque una de las cuatro desviaciones queda fijada por las otras tres.

2. La media es $\large 36/4=9$. Las desviaciones son −3, −1, +1 y +3. La suma de cuadrados es $\large 9+1+1+9=20$. La varianza muestral corregida es $\large 20/3\approx 6{,}67$ y la desviación estándar muestral es $\large \sqrt{20/3}\approx 2{,}58$. Al describir la lista, obtenemos $\sqrt{20/4}=\sqrt{5}\approx 2{,}24$.

3. Con (2, 2), la media muestral es 2 y ambas desviaciones son cero. El resultado es posible. La propiedad de insesgamiento corresponde al promedio sobre todas las muestras. Si conociéramos la media verdadera de 4, las dos diferencias serían −2. Al usar ese centro conocido, la estimación de la varianza sería $\large (4+4)/2=4$. También puede diferir de $\large 8/3$ en una extracción concreta.

</details>

<br>

---


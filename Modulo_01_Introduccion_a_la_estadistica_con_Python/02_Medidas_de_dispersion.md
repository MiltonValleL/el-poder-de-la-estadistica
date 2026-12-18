# Medidas de Dispersión (*rango, varianza y desviación estándar*)

**El poder de la estadística · Google | Módulo 1 · Estadística descriptiva | Milton Valle Lora**

<br>

[Volver al índice del módulo](./README.md)

<br>

> En marzo, dos ciudades registraron temperaturas medias de 66 °F y 64 °F. ¿En cuál de ellas representa mejor la media mensual la temperatura de un día cualquiera?

<br>

---

## 01 — Introducción y contexto

La [lección anterior](./01_Medidas_de_tendencia_central.md) nos ayudó a localizar el **centro** de los datos. **Ahora queremos saber cuánto se separan los valores entre sí y respecto de ese centro**. Esa variabilidad se llama `dispersión`.

<br>

| Conjunto | Valores | Suma | Media | Distancias a la media |
|---|---|---:|---:|---|
| A | 25, 30, 35 | 90 | **30** | 5, 0, 5 |
| B | 5, 10, 75 | 90 | **30** | 25, 20, 45 |

>Si tuvieras que adivinar un valor de cada conjunto usando solo la media, elegirías 30 en ambos.
>
>- En A te equivocarías como máximo en 5 unidades.
>- En B, incluso el valor más cercano está a 20 unidades de tu respuesta.

<br>

---

## 02 — Objetivos de aprendizaje

- **Calcular** las tres medidas de dispersión.

- **Distinguir** las fórmulas muestrales de las poblacionales.

- **Explicar** qué revela la variabilidad cuando dos medias son parecidas.

<br>

---

## 03 — Conocimientos previos

- Una **población** reúne todos los casos que quieres estudiar.

- Una **muestra** es un subconjunto que utilizas para aprender sobre esa población. La pregunta del análisis determina cuál de las dos estás describiendo.

- En una muestra de $\large n$ observaciones, $\large x_i$ representa el dato que ocupa la posición $\large i$ y $\large \bar{x}$ es la media.

- La **desviación** $\large x_i-\bar{x}$ indica cuánto se aparta el dato de la media y en qué dirección. Por ejemplo, si la `media es 10`, el valor 8 tiene desviación **−2** y está a una distancia de **2**.

<br>

---

## 04 — Fundamentos conceptuales

| Medida | Pregunta que responde | Si los datos son minutos |
|---|---|---|
| **Rango** | ¿Qué distancia separa los extremos? | Minutos |
| **Varianza** | ¿Qué magnitud tienen las desviaciones al cuadrado? | Minutos cuadrados |
| **Desviación estándar** | ¿Qué tan dispersos están los datos alrededor de la media? | Minutos |

<br>

### 4.1 — Rango

El **rango** $\large R$ es la diferencia entre el máximo y el mínimo. Si durante una semana en el Valle Central de Costa Rica se registraron temperaturas entre 67 °F y 77 °F, obtenemos

$$\LARGE
R = x_{\max} - x_{\min}= 77 - 67 = \boxed{10^\circ\mathrm{F}}
$$

El rango se calcula con rapidez, pero solo utiliza dos valores. Una semana con cinco días intermedios de 72 °F tendría el mismo rango que otra en la que todas las temperaturas fueran 67 °F o 77 °F.

<br>

### 4.2 — Varianza

Las desviaciones con signo suman cero. Si queremos medir cuánto se alejan los datos de la media, podemos **elevar cada desviación al cuadrado** antes de sumarlas. Así evitamos que se cancelen y damos más peso a las desviaciones grandes.

El símbolo $\large \sum$ indica que sumamos un término por cada observación. Para estimar la varianza poblacional a partir de una muestra aleatoria independiente de al menos dos datos, usamos la **varianza muestral** $\large s^2$.

$$\LARGE
s^2=\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}
$$

**¿Por qué dividimos entre $\large n-1$?**

🟣 [Profundizar en los grados de libertad y la corrección de Bessel](./02_01_Grados_de_libertad_y_correccion_de_Bessel.md)

<br>

### 4.3 — Desviación estándar

La **desviación estándar muestral** $\large s$ es la raíz cuadrada de la varianza muestral. Al extraer la raíz recuperamos las unidades originales.

$$\LARGE s = \sqrt{s^2} = \sqrt{\frac{\sum_{i=1}^{n}(x_i-\bar{x})^2}{n-1}}
$$

Una desviación estándar pequeña indica concentración alrededor de la media en comparación con otra serie de la misma escala. Si todos los datos son iguales, la desviación estándar es **cero**.

---

![Tres curvas normales centradas en cero. La azul es alta y estrecha, la verde tiene anchura intermedia y la roja es baja y ancha.](./figuras/02_distribuciones_normales.png)

En estas tres distribuciones normales, la media poblacional $\large \mu$ vale 0. La curva **azul continua** tiene desviación estándar poblacional $\large \sigma=1$, la **verde discontinua** tiene $\large \sigma=2$ y la **roja de raya y punto** tiene $\large \sigma=3$. Las tres encierran la misma área total, igual a 1. Al aumentar la dispersión, esa área se reparte sobre un intervalo más amplio y el pico baja.

---

<br>

> [!TIP]
> **Prueba mental.** Suma 10 a cada dato de una serie. La media aumenta en 10 y cada dato se desplaza con ella. Las desviaciones se conservan, al igual que el rango, la varianza y la desviación estándar.

<br>

### 4.4 — Población y muestra

Si dispones de los $\large N$ valores de la población de interés, calcula su media $\large \mu$ y divide la suma de cuadrados entre $\large N$. La varianza poblacional se representa con $\large \sigma^2$.

$$\LARGE
\sigma^2=\frac{1}{N}\sum_{i=1}^{N}(x_i-\mu)^2
\qquad
\sigma=\sqrt{\sigma^2}
$$

Por ejemplo, las temperaturas de todos los días de un marzo concreto constituyen la población si quieres describir **ese mes**. Si quieres generalizar a otros años, debes considerar qué tan representativo es ese marzo y cómo se relacionan las temperaturas de días consecutivos.

<br>

---

## 05 — ¿Qué medida conviene elegir y por qué?

**Elige la medida según la pregunta y las unidades en que necesitas comunicar el resultado.**

<br>

| Si necesitas… | Conviene usar | Ten en cuenta |
|---|---|---|
| Conocer la amplitud observada | **Rango** | Un solo extremo puede cambiarlo mucho. |
| Trabajar matemáticamente con desviaciones cuadráticas | **Varianza** | Sus unidades están al cuadrado. |
| Comparar la variabilidad de dos series de temperaturas | **Desviación estándar** | Se expresa en grados y es sensible a valores extremos. |

Cuando dos series tienen rangos iguales, compara también sus desviaciones estándar. Si sospechas que un dato extremo domina el resultado, revisa su origen y observa la distribución antes de sacar conclusiones.

<br>

---

## 06 — Ejemplo resuelto · De tres datos al clima de dos ciudades

### 6.1 — Cálculo muestral en cinco pasos

Trabajemos con la muestra **8, 10 y 12**. Su rango es $\large 12-8=4$.

<br>

**`Paso 1: Calculamos la media.`**

$$\LARGE
\bar{x}=\frac{8+10+12}{3}=10
$$

<br>

**`Paso 2: Restamos la media a cada valor y elevamos la diferencia al cuadrado`**

<br>

| Dato $\large x_i$ | Desviación $\large x_i-\bar{x}$ | Cuadrado $\large (x_i-\bar{x})^2$ |
|---:|---:|---:|
| 8 | −2 | 4 |
| 10 | 0 | 0 |
| 12 | +2 | 4 |
| **Suma** | **0** | **8** |

<br>

**`Paso 3: Sumamos la última columna`**.

Obtenemos $\large 4 + 0 + 4 = 8$.

<br>

**`Paso 4: Dividimos entre los dos grados de libertad para obtener la "varianza muestral"`**.

$$\LARGE
s^2=\frac{8}{3-1}=\boxed{4}
$$

<br>

**`Paso 5: Extraemos la raíz cuadrada para obtener la "desviación estándar muestral"`**

$$\LARGE
s=\sqrt{4}=\boxed{2}
$$

>Si esos mismos tres datos fueran la población completa:
>
>- La varianza sería $\large 8/3$
>- La desviación estándar sería $\large \sqrt{8/3}\approx 1{,}63$.

<br>

### 6.2 — Interpretación de las temperaturas de marzo

<br>

| Ciudad | Temperatura media | Desviación estándar |
|---|---:|---:|
| A | 66 °F | 3 °F |
| B | 64 °F | 16 °F |

Las medias difieren en apenas **2 °F**. Sin embargo:

- La desviación estándar de B es aproximadamente **5,33 veces** la de A.

- Las temperaturas de B están mucho más dispersas alrededor de su propia media.

> [!IMPORTANT]
> La `media de 66 °F` representa mejor un día típico de la **ciudad A** en el sentido de que sus temperaturas se concentran más cerca de ella. Los 16 °F de la ciudad B describen variabilidad observada.
>
>Para evaluar un pronóstico necesitamos comparar las predicciones con las temperaturas que efectivamente se registraron.

<br>

---

## 07 — Cálculo con Python · Comprobación opcional

<details>
<summary>🔵 <strong>Verificar los resultados con la biblioteca estándar de Python</strong></summary>

```python
from statistics import mean, variance, stdev, pvariance, pstdev

datos = [8, 10, 12]

print("Media y rango:", mean(datos), max(datos) - min(datos))

print("Varianza y desviación muestrales:", variance(datos), stdev(datos))

print(
    "Varianza y desviación poblacionales:",
    round(pvariance(datos), 2),
    round(pstdev(datos), 2),
)

assert variance(datos) == 4
assert stdev(datos) == 2
```

**Salida esperada**

```text
Media y rango: 10 4
Varianza y desviación muestrales: 4 2.0
Varianza y desviación poblacionales: 2.67 1.63
```

- Las funciones `variance()` y `stdev()` emplean el divisor $\large n-1$.

- Las funciones `pvariance()` y `pstdev()` tratan la lista como población completa.

</details>

<br><br>

---

## 08 — Aplicaciones prácticas · Sistemas eléctricos

**Ejemplo complementario**

Se realizan cinco pruebas de tiempo de operación en cada uno de dos relés bajo las mismas condiciones. Para describir estas pruebas como muestras, usamos la desviación estándar muestral.

<br>

| Relé | Tiempos de operación (ms) | Media | Rango | Desviación estándar |
|---|---|---:|---:|---:|
| A | 48, 50, 50, 50, 52 | 50 ms | 4 ms | 1,41 ms |
| B | 48, 48, 50, 52, 52 | 50 ms | 4 ms | 2,00 ms |

- Ambos relés tienen la misma `media de 50 ms` y el mismo `rango de 4 ms`.

- En el `relé A`, tres mediciones coinciden con la media. En el `relé B`, cuatro mediciones están en los extremos.

- La desviación estándar permite detectar esa diferencia. En el `relé A` es de **1,41 ms** y en el `relé B`, de **2,00 ms**.

- El `relé A` mostró mayor repetibilidad en estas pruebas. Para evaluar el cumplimiento de una especificación también necesitaríamos conocer el tiempo de operación esperado y su tolerancia.

<br>

---

## 09 — Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| `Concluir que dos series varían igual porque tienen la misma media` | Compara sus medidas de dispersión. |
| `Usar el rango como descripción completa` | Examina también los valores interiores. |
| `Confundir la desviación estándar con el promedio de distancias absolutas` | Recuerda el orden de las operaciones. Eleva al cuadrado, suma, divide y extrae la raíz. |
| `Elegir el divisor según el tamaño de la lista` | Identifica la población que quieres describir o estimar. |
| `Interpretar una desviación estándar como error máximo` | Puede haber observaciones a más de una desviación estándar de la media. |

<br>

---

## 10 — Ideas clave y repaso activo

- `Rango` → distancia entre los extremos

- `Varianza` → dispersión en unidades al cuadrado

- `Desviación estándar` → dispersión en las unidades originales

---

Intenta resolver estas preguntas sin consultar las secciones anteriores.

1. Para la muestra **4, 7 y 10**, calcula el rango, la varianza y la desviación estándar.

2. Si duplicas cada dato, ¿qué ocurre con las tres medidas?

3. Dos relés tienen la misma media y el mismo rango. ¿Cómo explicarías que uno tenga una desviación estándar menor?

<br>

<details>
<summary>🟢 <strong>Comprobar respuestas y razonamiento</strong></summary>

1. La media es 7 y el rango es **6**. Las desviaciones son −3, 0 y 3. La suma de cuadrados es 18. Al dividir entre 2 obtenemos una varianza muestral de **9** y al extraer la raíz obtenemos una desviación estándar de **3**.

2. Con 8, 14 y 20, el rango se duplica a **12**. Cada desviación se duplica y su cuadrado se multiplica por cuatro. La varianza pasa a **36** y la desviación estándar a **6**.

3. La media y los extremos pueden coincidir aunque los valores interiores se distribuyan de otra manera. En el ejemplo, el `relé A` concentra más mediciones en 50 ms y acumula menos desviación cuadrática que el `relé B`.

</details>

<br>

---


# Medidas de Posición (*percentiles y cuartiles*)

**El poder de la estadística · Google | Módulo 1 · Estadística descriptiva | Milton Valle Lora**

<br>

[Volver al índice del módulo](./README.md)

<br>

> Un jugador marcó 23 goles esta temporada. Superó la mediana de su equipo. ¿Le alcanza para estar entre el 25 % de los jugadores con más goles?

<br>

---

## 01 — Introducción y contexto

En un equipo de ocho jugadores, marcar **23 goles** puede ser suficiente para liderar la tabla. En otro, si dos compañeros marcaron más, esos mismos **23 goles** dejan al jugador en tercer lugar. ¿Qué cambió? El grupo con el que lo comparamos.

La [tendencia central](./01_Medidas_de_tendencia_central.md) nos ayuda a describir un valor típico y la [dispersión](./02_Medidas_de_dispersion.md) indica cuánto varían los datos. Las **medidas de posición** añaden otra perspectiva. `Una vez ordenados los valores`, permiten ubicar una observación en la parte inferior, central o superior del grupo.

<br>

---

## 02 — Objetivos de aprendizaje

- **Interpretar** un percentil en relación con su grupo de referencia.

- **Calcular** los tres cuartiles mediante las medianas de las dos mitades y del conjunto completo.

- **Distinguir** el intervalo que contiene la mitad central de los datos de la amplitud de ese intervalo.

- **Construir** el resumen de cinco números y leerlo en un diagrama de caja y bigotes.

- **Justificar** si un valor pertenece al cuarto superior de un conjunto de observaciones.

<br>

---

## 03 — Conocimientos previos

- **Orden ascendente**. Coloca los datos de menor a mayor y conserva todas las repeticiones.

- **Mediana**. Si hay una cantidad impar de datos, toma el valor central. Si es par, promedia los dos valores centrales.

- **Porcentaje**. El 25 % equivale a una cuarta parte. En un grupo de ocho personas, esa fracción corresponde a dos personas.

- **Grupo de referencia**. Es el conjunto con el que comparas una observación. Para evaluar la posición de un jugador, importa si consideras a su equipo o a toda la liga.

<br>

---

## 04 — Fundamentos conceptuales

| Concepto | Pregunta que responde | Operación clave |
|---|---|---|
| **Percentil** | ¿Qué valor marca una posición porcentual? | Localizar un punto de corte en los datos ordenados. |
| **Cuartiles** | ¿Dónde termina cada cuarto de la distribución? | Identificar los cortes del 25 %, 50 % y 75 %. |
| **Rango intercuartílico** | ¿Cuánto se extiende la mitad central? | Restar el primer cuartil del tercero. |
| **Resumen de cinco números** | ¿Dónde están los extremos y los cortes interiores? | Reunir el mínimo, los tres cuartiles y el máximo. |

<br>

### 4.1 — Percentiles · De la posición al valor

El **percentil** de orden $\large p$, escrito $\large P_p$, es el valor de corte asociado al $\large p\,\%$ de la distribución acumulada. El orden indica una posición porcentual y el corte se expresa en las unidades de la variable.

Por ejemplo, si el percentil 90 de la duración de las interrupciones es **42 minutos**, aproximadamente nueve de cada diez interrupciones duraron **42 minutos o menos**. El **90** indica la posición y el **42** indica la duración.

La pregunta inversa también es útil. Si conocemos una puntuación, ¿qué proporción del grupo quedó por debajo de ella? Esa posición porcentual se denomina **rango percentil**. Para calcularlo hay que especificar cómo se cuentan los empates.

<br>

**Ejemplo · Tres exámenes con escalas distintas**

Supongamos que los informes de tres exámenes sitúan al estudiante en el percentil 50 de cada grupo.

| Examen | Escala en puntos | Puntuación obtenida | Posición informada |
|---|---:|---:|---|
| SAT | 400 a 1600 | 1000 | Percentil 50 |
| ACT | 1 a 36 | 20 | Percentil 50 |
| Examen escolar | 0 a 100 | 70 | Percentil 50 |

En los tres casos, el estudiante se sitúa en el **centro de su grupo**. En el examen escolar obtuvo el **70 % de los puntos posibles** y quedó en el **percentil 50**. Ambas afirmaciones son compatibles porque una compara la nota con el máximo posible y la otra la compara con las notas de sus compañeros.

<details>
<summary>🟠 <strong>Revisar cómo afectan los empates a la interpretación</strong></summary>

Considera cinco notas ordenadas, **6, 7, 7, 7 y 9**. La mediana es **7**. Solo una nota de cinco queda estrictamente por debajo de 7 (**20 %**) y cuatro de cinco quedan en 7 o por debajo (**80 %**).

El percentil 50 sigue siendo **7**. Con empates, afirmar que exactamente la mitad obtuvo una nota menor puede inducir a error. Si necesitas una proporción exacta, cuenta los casos y especifica si incluyes los empates.

</details>

<br>

### 4.2 — Cuartiles · Tres cortes para cuatro grupos

Los **cuartiles** son tres puntos de corte que dividen la distribución ordenada en cuatro partes de aproximadamente igual cantidad de observaciones. Usamos la letra $\large Q$ y un subíndice para identificar cada corte.

| Cuartil | Percentil equivalente | Método de las medianas de las mitades |
|---|---|---|
| Primero o inferior, $\large Q_1$ | $\large P_{25}$ | Mediana de la mitad inferior. |
| Segundo, $\large Q_2$ | $\large P_{50}$ | Mediana de todos los datos. |
| Tercero o superior, $\large Q_3$ | $\large P_{75}$ | Mediana de la mitad superior. |

Primero calcula la mediana del conjunto completo. Si hay una cantidad par de observaciones, separa el conjunto en dos mitades del mismo tamaño. Si la cantidad es impar, en estos apuntes dejaremos fuera de ambas mitades la observación central. Después calcula la mediana de cada mitad.

> [!TIP]
> **Prueba mental.** Ordena cuatro tarjetas con los números 2, 4, 6 y 20. Los cortes quedan en 3, 5 y 13. Cada grupo contiene una tarjeta, aunque las distancias entre los cortes son diferentes.

<br>

### 4.3 — Rango intercuartílico · La amplitud del centro

El **rango intercuartílico** (RIC, también llamado IQR por sus siglas en inglés) mide la distancia entre el primer y el tercer cuartil.

$$\LARGE
\boxed{\mathrm{RIC}=Q_3-Q_1=P_{75}-P_{25}}
$$

Si el primer cuartil es **5 minutos** y el tercero es **18 minutos**, el intervalo central va de **5** a **18 minutos**. Su amplitud es **13 minutos**.

> [!IMPORTANT]
>- Los cuartiles indican **posición**.
>- Su diferencia mide **dispersión** y conserva las unidades originales.

<br>

### 4.4 — Resumen de cinco números · Del mínimo al máximo

El **resumen de cinco números** reúne, en orden, el **mínimo**, el **primer cuartil**, la **mediana**, el **tercer cuartil** y el **máximo**.

En un diagrama de caja horizontal, los bordes de la caja marcan el primer y el tercer cuartil. La línea interior indica la mediana y el ancho de la caja representa el RIC. En la versión que usaremos, los bigotes se extienden hasta el mínimo y el máximo.

<details>
<summary>🟠 <strong>Comprobar qué representan los bigotes en otras gráficas</strong></summary>

Una convención habitual fija límites a una distancia de **1,5 veces el RIC** por debajo del primer cuartil y por encima del tercero. Cada bigote llega hasta el dato más extremo que permanece dentro de esos límites. Los valores que quedan fuera se dibujan como puntos separados.

Antes de leer un bigote como máximo o mínimo, comprueba la convención de la gráfica.

</details>

<br>

---

## 05 — ¿Qué medida conviene elegir y por qué?

**Empieza por la pregunta que necesitas responder.** Si buscas el umbral que separa al cuarto superior, necesitas el tercer cuartil. Si buscas la variabilidad de la mitad central, necesitas dos cortes y su diferencia.

```mermaid
flowchart TD
    A{"¿Qué necesitas describir?"}
    A -->|"Un punto de corte"| B{"¿En qué posición?"}
    B -->|"En el centro"| C["Mediana o segundo cuartil"]
    B -->|"En el 25 % o el 75 %"| D["Primer o tercer cuartil"]
    B -->|"En otra posición, como el 90 %"| E["Percentil correspondiente"]
    A -->|"La amplitud del centro"| F["Rango intercuartílico"]
    A -->|"El centro y ambos extremos"| G["Resumen de cinco números"]
```

Si la pregunta exige saber **cuántas** observaciones superan un umbral, vuelve a los datos y cuéntalas. Un corte por sí solo puede dejar dudas cuando varios valores coinciden con él.

<br>

---

## 06 — Ejemplo resuelto · Goles por jugador en una temporada

El equipo tiene ocho jugadores. Queremos averiguar si quien marcó **23 goles** está entre los **dos máximos goleadores**.

<br>

### 6.1 — Ordenar los datos y localizar la mediana

Cada columna representa a un jugador, ordenado por sus goles de menor a mayor.

| Posición | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| Goles | 11 | 12 | 14 | **18** | **22** | 23 | 27 | 33 |

Los dos valores centrales ocupan las posiciones cuarta y quinta.

$$\LARGE
Q_2=\frac{18+22}{2}=\boxed{20}
$$

Cuatro jugadores marcaron menos de **20 goles** y cuatro marcaron más. Ninguno necesitó marcar exactamente **20** para que ese valor fuera la mediana.

<br>

### 6.2 — Calcular las medianas de las dos mitades

La **mitad inferior** contiene 11, **12**, **14** y 18 goles.

$$\LARGE
Q_1=\frac{12+14}{2}=\boxed{13}
$$

La **mitad superior** contiene 22, **23**, **27** y 33 goles.

$$\LARGE
Q_3=\frac{23+27}{2}=\boxed{25}
$$

El corte superior queda entre **23** y **27 goles**. Podemos comprobarlo agrupando a los jugadores según los tres cortes.

| Grupo | Goles observados | Jugadores |
|---|---|---:|
| Cuarto inferior | 11 y 12 | 2 |
| Segundo cuarto | 14 y 18 | 2 |
| Tercer cuarto | 22 y **23** | 2 |
| Cuarto superior | 27 y 33 | 2 |

<br>

### 6.3 — Medir la dispersión central

$$\LARGE
\mathrm{RIC}=25-13=\boxed{12\ \text{goles}}
$$

El intervalo de **13** a **25 goles** contiene los cuatro registros centrales, **14, 18, 22 y 23**. La amplitud se calcula con los **cortes**. Restar 14 de 23 daría la distancia entre dos observaciones interiores.

<br>

### 6.4 — Leer el resumen de cinco números

| Mínimo | Primer cuartil | Mediana | Tercer cuartil | Máximo |
|---:|---:|---:|---:|---:|
| 11 | 13 | 20 | 25 | 33 |

![Diagrama de caja en goles con bigotes en 11 y 33, caja de 13 a 25 y mediana en 20. Debajo se muestran los ocho registros y se destaca el 23.](./figuras/03_caja_goles.png)

Cada punto representa a un jugador. El punto de **23 goles** está a la derecha de la mediana y todavía dentro de la caja. Solo los puntos de **27** y **33 goles** quedan a la derecha del tercer cuartil.

> [!IMPORTANT]
> **El jugador con 23 goles ocupa el tercer lugar de mayor a menor.** Superó la mediana de 20 goles, pero el 25 % superior está formado por los dos jugadores que marcaron 27 y 33 goles.

<br>

---

## 07 — Cálculo con Python · Comprobación opcional

<br>

<details>
<summary>🔵 <strong>Verificar los cuartiles y la posición del jugador con Python</strong></summary>

La función siguiente utiliza la biblioteca estándar de Python. Recibe al menos dos valores y aplica el método de las medianas de las mitades.

```python
from statistics import median


def resumen_cinco(datos):
    ordenados = sorted(datos)
    if len(ordenados) < 2:
        raise ValueError("Se necesitan al menos dos datos.")
    mitad = len(ordenados) // 2
    inferior = ordenados[:mitad]
    superior = ordenados[-mitad:]
    return (
        ordenados[0],
        median(inferior),
        median(ordenados),
        median(superior),
        ordenados[-1],
    )


goles = [11, 12, 14, 18, 22, 23, 27, 33]
resumen = resumen_cinco(goles)
minimo, q1, q2, q3, maximo = resumen

print("Resumen de cinco números", resumen)
print("RIC en goles", q3 - q1)
print("Goles por encima de Q3", sorted(g for g in goles if g > q3))
print("Jugadores con más de 23 goles", sum(g > 23 for g in goles))
```

**Salida esperada**

```text
Resumen de cinco números (11, 13.0, 20.0, 25.0, 33)
RIC en goles 12.0
Goles por encima de Q3 [27, 33]
Jugadores con más de 23 goles 2
```

Las dos porciones toman la misma cantidad de datos desde cada extremo. Con una cantidad impar, la observación central solo interviene en la mediana del conjunto completo.

</details>

<br>

>>---

<br>
<details>
<summary>🟠 <strong>Entender por qué otro programa podría devolver cuartiles distintos</strong></summary>

Con estos ocho datos, la interpolación lineal que reparte el recorrido entre el primer dato y el último en siete pasos sitúa el 25 % a **1,75 pasos** del primero. El corte queda a tres cuartas partes del camino entre 12 y 14, en **13,5**. El 75 % cae a **5,25 pasos** del primero, entre 23 y 27, en **24**.

Así se obtiene un RIC de **10,5 goles**. Para reproducir los **12 goles** del cálculo manual, utiliza las medianas de las mitades. Al comparar informes, comprueba que ambos empleen el mismo método.

</details>

<br><br>

---

## 08 — Aplicaciones prácticas · Duración de interrupciones eléctricas

**Ejemplo complementario**

Una empresa selecciona ocho interrupciones de cada uno de dos alimentadores. Quiere saber en cuál varía más la duración de la mitad central de los eventos. Las duraciones se expresan en minutos.

| Alimentador | Duraciones ordenadas (min) | Primer cuartil | Mediana | Tercer cuartil | RIC |
|---|---|---:|---:|---:|---:|
| A | 4, 8, 10, 11, 13, 14, 16, 60 | 9 | 12 | 15 | **6** |
| B | 4, 5, 7, 10, 14, 17, 19, 60 | 6 | 12 | 18 | **12** |

En A, los pares interiores de cada mitad son **8 y 10** y **14 y 16**. Sus promedios dan **9** y **15 minutos**. En B, los pares **5 y 7** y **17 y 19** dan **6** y **18 minutos**.

- Ambos alimentadores tienen la misma mediana de **12 minutos** y el mismo rango total de **56 minutos**.

- En A, la caja se extiende de **9** a **15 minutos**. En B, de **6** a **18 minutos**. La mitad central de B abarca el doble de minutos que la de A.

- Si el objetivo es investigar la variabilidad central, conviene revisar primero los eventos de **B**. Si interesa la interrupción más larga, ambos registran **60 minutos** y merecen atención.

- La comparación describe las dos **muestras**. Para extenderla a todas las interrupciones del año habría que evaluar cómo se seleccionaron los eventos y si se cubrieron períodos comparables.

<br>

---

## 09 — Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| `Percentil 75 significa 75 % de aciertos` | Distingue la posición en el grupo del porcentaje de puntos obtenidos. |
| `Cuatro grupos requieren cuatro cortes` | Dibuja tres divisiones interiores y cuenta los cuatro grupos resultantes. |
| `Cada cuarto tiene el mismo ancho` | Compara la cantidad de observaciones y después las distancias entre los cortes. |
| `El RIC va de 13 a 25` | Indica por separado el intervalo de 13 a 25 goles y su amplitud de 12 goles. |
| `Estar sobre la mediana basta para entrar al cuarto superior` | Compara con el tercer cuartil y revisa los empates en el límite. |
| `Los bigotes siempre llegan a los extremos` | Consulta la convención utilizada y busca puntos fuera de los bigotes. |

<br>

---

## 10 — Ideas clave y repaso activo

- `Percentil` → valor de corte asociado a una posición porcentual dentro de un grupo.

- `Cuartiles` → tres cortes que corresponden a los percentiles 25, 50 y 75.

- `Rango intercuartílico` → amplitud de la caja en las unidades de los datos.

- `Resumen de cinco números` → mínimo, primer cuartil, mediana, tercer cuartil y máximo.

---

Intenta resolver estas preguntas sin consultar las secciones anteriores.

1. Ocho interrupciones duraron **3, 5, 7, 9, 11, 15, 17 y 25 minutos**. ¿Cuáles son los tres cuartiles y el RIC?

2. La última duración se corrige de **25** a **85 minutos**. ¿Qué cambia en el resumen de cinco números, en el rango total y en el RIC? ¿Por qué?

3. En otro registro se observan **3, 5, 7, 9, 11, 16, 16 y 25 minutos**. Se quiere revisar exactamente el 25 % de los eventos más largos. ¿Basta con seleccionar todas las duraciones mayores o iguales al tercer cuartil? ¿Qué criterio propondrías?

<br>

<details>
<summary>🟡 <strong>Consultar una pista sin ver las soluciones</strong></summary>

Separa cada lista en dos mitades de cuatro elementos. Identifica qué parejas determinan los cortes. Para la última pregunta, compara cuántos eventos necesitas seleccionar con cuántos cumplen la condición.

</details>

<br>

>>---

<br>


<details>
<summary>🟢 <strong>Comprobar respuestas y razonamiento</strong></summary>

1. Los pares centrales son **5 y 7** en la mitad inferior, **9 y 11** en el conjunto completo y **15 y 17** en la mitad superior. Por tanto, $\large Q_1=6$, $\large Q_2=10$ y $\large Q_3=16$ minutos. El RIC es **16 − 6 = 10 minutos**.

2. El resumen pasa de **(3, 6, 10, 16, 25)** a **(3, 6, 10, 16, 85)**. Solo cambia el máximo. El rango total aumenta de **22** a **82 minutos**. El RIC permanece en **10 minutos** porque el valor corregido sigue siendo el último y no interviene en los pares que determinan los cuartiles.

3. El tercer cuartil es el promedio de **16 y 16**, es decir, **16 minutos**. Con el criterio de mayor o igual se seleccionan **tres de ocho eventos (37,5 %)**. Con mayor estricto se selecciona **uno de ocho (12,5 %)**. Para revisar exactamente dos casos, se incluye el de **25 minutos** y se desempata entre los de **16 minutos** con una regla acordada de antemano, por ejemplo, priorizar el que afectó a más usuarios. Si solo se dispone de las duraciones, se puede sortear uno de los dos y documentar el procedimiento.

</details>

<br>

---

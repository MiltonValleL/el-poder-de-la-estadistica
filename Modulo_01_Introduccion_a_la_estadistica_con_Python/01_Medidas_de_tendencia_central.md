# Medidas de tendencia central — Media, mediana y moda

**El poder de la estadística · Google | Módulo 1 · Estadística descriptiva | Milton Valle Lora**

[Volver al índice del módulo](./README.md)

> Si nueve de cada diez viviendas cuestan 100 000 USD, ¿cómo puede ser que el precio promedio sea de 190 000 USD?

<br>

---

## 01 — Introducción y contexto

Al explorar datos, conviene responder dos preguntas. **¿Dónde está el centro?** Las medidas de tendencia central lo describen desde distintas perspectivas. **¿Cuánto varían los datos?** Las medidas de dispersión describen esa variabilidad.

Por ejemplo, tanto `7, 8, 9` como `1, 8, 15` tienen media y mediana iguales a **8**. Sin embargo, el segundo conjunto se extiende mucho más. Conocer el centro es un primer paso para explorar una distribución.

<br>

---

## 02 — Objetivos de aprendizaje

Al terminar, podrás **calcular** las tres medidas, **explicar** cómo influye un valor extremo y **justificar** qué medida comunicar según la pregunta del análisis.

<br>

---

## 03 — Conocimientos previos

En el ejemplo de las viviendas, cada casa es una **observación** y su precio es una **variable cuantitativa**. En una encuesta, la valoración del servicio es una **variable categórica**. La **frecuencia** indica cuántas veces aparece cada valor o categoría.

<br>

---

## 04 — Fundamentos conceptuales

| Medida | Pregunta que responde | Operación clave |
|---|---|---|
| **Media** | ¿Cuánto correspondería a cada observación si repartiéramos el total por igual? | Sumar y dividir |
| **Mediana** | ¿Qué valor ocupa el centro al ordenar los datos? | Ordenar y localizar |
| **Moda** | ¿Qué valor o categoría aparece más veces? | Contar y comparar |

<br>

### 4.1 — Media aritmética

La **media** incorpora la magnitud de cada observación. Si $x_i$ representa cada valor y $n$ es la cantidad de datos, la media muestral es

$$
\bar{x}=\frac{1}{n}\sum_{i=1}^{n}x_i
=\frac{5+7+8+10+70}{5}=\frac{100}{5}=\boxed{20}
$$

Cuatro de los cinco valores están por debajo de 20. El **70** eleva la media porque aporta por sí solo el 70 % de la suma.

> [!NOTE]
> La primera enumeración de la transcripción omite el **7**. La lista ordenada del video permite recuperar los cinco valores y verificar la suma de 100.

<br>

### 4.2 — Mediana

La **mediana** depende de la posición de los datos ordenados. Al menos la mitad de las observaciones son menores o iguales a ella y al menos la mitad son mayores o iguales. Esta definición también funciona cuando hay empates.

| Cantidad | Datos ordenados con el centro destacado | Mediana |
|---|---|---|
| Impar | 5, 7, **8**, 10, 70 | **8** |
| Par, al agregar 4 | 4, 5, **7**, **8**, 10, 70 | **(7 + 8) / 2 = 7,5** |

Si $x_{(k)}$ es el dato que ocupa la posición $k$ al ordenar de menor a mayor, empezando en 1, entonces

$$
\mathrm{Mediana}=
\begin{cases}
x_{((n+1)/2)} & \text{si } n \text{ es impar} \\
\dfrac{x_{(n/2)}+x_{(n/2+1)}}{2} & \text{si } n \text{ es par}
\end{cases}
$$

> [!TIP]
> **Prueba mental.** Sustituye 70 por 700 en la lista de cinco datos. La media pasa de **20 a 146**. La mediana sigue en **8** porque el tercer dato conserva su posición. Así se entiende la resistencia de la mediana a los valores extremos.

<br>

### 4.3 — Moda

La **moda** es el valor o categoría de mayor frecuencia. Siguiendo la convención del curso, si ningún valor se repite, el conjunto carece de moda.

| Datos | Frecuencia máxima | Resultado |
|---|---:|---|
| 1, 2, 3, 4, 5 | 1 | Sin moda |
| 1, 3, 3, 5, 7 | 2 | Una moda, **3** |
| 1, 2, 2, 4, 4 | 2 | Dos modas, **2 y 4** |

En la encuesta del video, las opciones son *mala*, *mediocre*, *buena* y *excelente*. La barra más alta corresponde a **mala**. Esa es la moda. Para saber si más del 50 % eligió esa respuesta, también necesitaríamos conocer las frecuencias.

## 05 — ¿Qué medida conviene elegir y por qué?

**Elige primero la pregunta que quieres responder.** Para una misma variable puede ser útil informar más de una medida.

```mermaid
flowchart TD
    A{"¿Qué quieres conocer?"}
    A -->|"Lo más frecuente"| B["Moda"]
    A -->|"El centro de datos numéricos"| C{"¿Qué debe representar?"}
    C -->|"El total repartido por igual"| D["Media"]
    C -->|"La posición central"| E["Mediana"]
    D --> F["Comprueba cuánto influyen los extremos"]
    E --> G["Útil para describir un caso típico con extremos"]
```

<br>

---

## 06 — Ejemplo resuelto · El precio de diez viviendas

Nueve casas cuestan **100 000 USD** cada una y una cuesta **1 000 000 USD**. El precio total es de **1 900 000 USD**.

$$
\bar{x}=\frac{9(100\,000)+1\,000\,000}{10}=\boxed{190\,000\text{ USD}}
$$

Al ordenar los diez precios, las posiciones **5 y 6** corresponden a casas de 100 000 USD. La **mediana** es **100 000 USD**. Ese precio también es la **moda** porque aparece nueve veces.

> [!IMPORTANT]
> **Para orientar a un comprador**, comunicaría la mediana de 100 000 USD y añadiría que nueve de las diez casas visitadas tienen ese precio. **Para repartir el costo total** entre diez socios a partes iguales, usaría la media de 190 000 USD. Ambas cifras describen las mismas diez viviendas.

<br>

---

## 07 — Cálculo con Python · Comprobación opcional

<details>
<summary>Verificar los resultados con la biblioteca estándar de Python</summary>

```python
from statistics import mean, median, multimode

datos = [5, 7, 8, 10, 70]
precios = [100_000] * 9 + [1_000_000]

assert mean(datos) == 20
assert median(datos) == 8
assert median(datos + [4]) == 7.5
assert multimode([1, 2, 2, 4, 4]) == [2, 4]

print(mean(precios), median(precios), multimode(precios))
# 190000 100000.0 [100000]
```

Si todos los valores son distintos, `multimode()` devuelve todos porque empatan en frecuencia. Para seguir la convención del curso, indica «sin moda» cuando ninguno se repite.

</details>

<br>

---

## 08 — Aplicaciones prácticas · Sistemas eléctricos

**Ejemplo complementario.** Cinco interrupciones de servicio duraron 5, 7, 8, 10 y 70 minutos. Para describir el evento típico, informa la **mediana de 8 minutos**. Para recuperar el tiempo acumulado, multiplica la **media de 20 minutos** por los cinco eventos. Obtienes **100 minutos**.

El evento de 70 minutos merece una revisión propia. Si lo eliminaras por ser extremo, perderías el 70 % del tiempo acumulado.

<br>

---

## 09 — Errores frecuentes

| Error | Cómo evitarlo |
|---|---|
| Buscar la posición central en el orden de llegada | Ordena los valores antes de calcular la mediana. |
| Elegir el número más grande como moda | Compara las frecuencias de aparición. |
| Interpretar cualquier promedio como un caso típico | Contrasta media y mediana e inspecciona la distribución. |
| Descartar automáticamente un valor extremo | Verifica su origen y determina si representa un evento real. |

<br>

---

## 10 — Ideas clave y repaso activo

**Media → magnitud · Mediana → posición · Moda → frecuencia**

Intenta resolver estas preguntas sin consultar las secciones anteriores.

1. Para **12, 4, 4, 8, 32**, ¿cuáles son las tres medidas?
2. Si 32 cambia a 92, ¿qué medida cambia y cuánto?
3. Una valoración recibe 40 de 100 votos y las otras dos reciben 35 y 25. ¿Cuál es la moda? ¿Hay mayoría absoluta?

<details>
<summary>Comprobar respuestas y razonamiento</summary>

1. Al ordenar obtenemos 4, 4, 8, 12, 32. La **media** es 60 / 5 = **12**, la **mediana** es **8** y la **moda** es **4**.
2. La suma aumenta en 60. La **media** aumenta en 60 / 5 = **12** y llega a **24**. La posición central y las frecuencias permanecen iguales.
3. La categoría con **40 votos** es la moda. Representa el 40 %, por lo que carece de mayoría absoluta.

</details>

<br>

---

## 11 — Fuentes y lecturas complementarias

- **Fuente principal** · Google, *El poder de la estadística* → *Estadística descriptiva* → *Medidas de tendencia central*. Resumen elaborado a partir de la transcripción del video.
- **Material complementario** · La notación formal, el diagrama, la comprobación en Python, el ejemplo eléctrico y las preguntas de repaso amplían el contenido del video.
- **Conexión con el siguiente tema** · Al estudiar las **medidas de dispersión**, vuelve a los dos conjuntos de la introducción. ¿Cómo cuantificarías la diferencia entre ellos?

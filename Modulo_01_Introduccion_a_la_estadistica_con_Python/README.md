# Módulo 1 · Introducción a la estadística con Python

**El poder de la estadística · Google · Curso 3 | Apuntes de Milton Valle Lora**

> ¿Qué podemos afirmar sobre los datos que observamos y qué podemos inferir sobre una población más amplia?

[Repasar las medidas de tendencia central](./01_Medidas_de_tendencia_central.md)

## 01 — Panorama del módulo

La **estadística descriptiva** resume los datos observados. La **estadística inferencial** utiliza una muestra para sacar conclusiones sobre una población y expresar la incertidumbre de esas conclusiones. En este módulo aprenderás a distinguir ambas tareas y a calcular e interpretar medidas descriptivas con Python.

Imagina que una empresa eléctrica quiere conocer la duración de las interrupciones del último año. Si calcula la mediana de 100 eventos seleccionados, describe esos 100 eventos. Si usa el resultado para estimar la mediana de todas las interrupciones del año, hace una inferencia. Para juzgar esa estimación importa saber cómo se seleccionaron los eventos.

| Concepto | En el ejemplo |
|---|---|
| **Población** | Todas las interrupciones de la empresa durante el año estudiado. |
| **Muestra** | Los 100 eventos seleccionados para el análisis. |
| **Parámetro** | La mediana de duración de toda la población. |
| **Estadístico** | La mediana calculada con los 100 eventos de la muestra. |

## 02 — Objetivos de aprendizaje

Al completar el módulo podrás…

1. Distinguir la estadística descriptiva de la inferencial.
2. Explicar cómo se relacionan una población y una muestra.
3. Diferenciar un parámetro poblacional de un estadístico muestral.
4. Calcular e interpretar la media, la mediana y la moda.
5. Medir la dispersión mediante el rango, la varianza y la desviación estándar.
6. Localizar percentiles y cuartiles y calcular el rango intercuartílico.
7. Usar Python para calcular estadísticas descriptivas e interpretar los resultados.

## 03 — Guía de consulta rápida

| Pregunta | Medidas | Aplicación al ejemplo eléctrico |
|---|---|---|
| **¿Dónde está el centro?** | Media, mediana y moda | ¿Cuánto dura una interrupción típica? |
| **¿Cuánto varían los datos?** | Rango, varianza y desviación estándar | ¿Las duraciones son parecidas o muy distintas? |
| **¿Qué posición ocupa un valor?** | Percentiles y cuartiles | ¿Qué duración deja aproximadamente al 90 % de los eventos en ese valor o por debajo? |

> [!TIP]
> **El rango intercuartílico conecta posición y dispersión.** Los cuartiles $Q_1$ y $Q_3$ indican posiciones. Su diferencia, $\mathrm{RIC}=Q_3-Q_1$, mide la amplitud del 50 % central de los datos.

## 04 — Índice de contenidos y apuntes

El índice sigue el orden del curso. Los enlaces abren apuntes disponibles. La numeración de los archivos sigue el orden en que se incorporan al repositorio.

### A · Presentación del curso

- Introducción al curso 3, recursos y consejos de estudio.
- Evan comparte cómo participar y conectar con otras personas.
- Panorama del curso y bienvenida al módulo 1.

### B · El papel de la estadística en la ciencia de datos

- La estadística en la ciencia de datos y su aplicación en pruebas A/B.
- Estadística descriptiva e inferencial.
- Cuestionario sobre el papel de la estadística en la ciencia de datos.

### C · Estadística descriptiva

| Tema | Material del curso | Apuntes |
|---|---|---|
| Tendencia central | Video de 4 min y lectura de 8 min | [Media, mediana y moda](./01_Medidas_de_tendencia_central.md) |
| Dispersión | Video de 6 min y lectura de 8 min | Por incorporar |
| Posición | Video de 7 min y lectura de 8 min | Por incorporar |

El bloque incluye una actividad interactiva de estadística descriptiva, una intervención de Alok sobre soluciones basadas en datos y un cuestionario de repaso.

### D · Cálculo de estadísticas descriptivas con Python

| Actividad | Duración |
|---|---:|
| Laboratorio guiado con anotaciones | 20 min |
| Video de cálculo de estadísticas descriptivas | 10 min |
| Laboratorio de exploración de estadísticas descriptivas | 60 min |
| Laboratorio con la solución de referencia | 20 min |

El bloque termina con un cuestionario sobre el cálculo de estadísticas con Python.

### E · Cierre del módulo

- Síntesis del módulo y glosario de términos.
- Evaluación final del módulo 1.

## 05 — Repaso activo

Antes de abrir los apuntes, intenta responder de memoria.

1. Si una empresa registra todas sus interrupciones del año, ¿la mediana anual de esas duraciones es un parámetro o un estadístico respecto de esa población?
2. Si dos regiones tienen igual mediana, ¿qué compararías para saber en cuál varían más las duraciones?
3. Si $Q_1=5$ minutos y $Q_3=18$ minutos, ¿cuánto mide el rango intercuartílico y qué representa?

<details>
<summary>Ver respuestas razonadas</summary>

1. Es un **parámetro** porque se incluyeron todos los eventos de la población definida.
2. Compararía una **medida de dispersión** en ambas regiones. Por ejemplo, el rango intercuartílico muestra cuánto se extiende la mitad central de las duraciones.
3. El rango intercuartílico es **18 − 5 = 13 minutos**. Es la amplitud del intervalo entre el primer y el tercer cuartil.

</details>

---

**Fuente** · Programa del módulo 1 del curso de Google. Los ejemplos eléctricos y las preguntas de repaso son material complementario.

# 07 - Lógica de Fusión y Alertas

Esta página documenta el componente central del sistema: cómo se combinan señales de naturaleza heterogénea en juicios de riesgo interpretables, y cómo esos juicios se traducen en alertas.

El sistema implementa **tres evaluaciones independientes** que operan sobre escalas temporales y fundamentos distintos.

| Evaluación | Escala temporal | Fundamento | Salida |
|---|---|---|---|
| Índice de riesgo por variación | Tiempo real | Empírico, relativo a una línea base registrada | Semáforo estable |
| Déficit de presión de vapor | Tiempo real | Físico, ecuación de Tetens | Semáforo intermitente y pantalla dedicada |
| Índice de sequía por periodo | Promedios acumulados | Condiciones booleanas ponderadas | Alerta de sequía de largo plazo |

La justificación de esta multiplicidad es que cada evaluación responde una pregunta diferente. La primera pregunta cuánto ha cambiado la situación respecto a un punto de referencia. La segunda, qué tan intensa es la demanda evaporativa del aire en este momento. La tercera, si las condiciones adversas persisten a lo largo del tiempo.

---

## 1. Índice de riesgo por variación

### 1.1 Fundamento

Esta evaluación no juzga valores absolutos sino **variaciones respecto a un punto de partida** que el operador registra explícitamente desde el menú.

**Criterio de esta decisión:** las condiciones normales varían según el sitio de instalación, la altitud y la temporada. Un conjunto de umbrales absolutos fijos sería válido únicamente para la ubicación exacta donde se calibraron. Evaluar variaciones otorga portabilidad al sistema entre sitios distintos sin requerir recompilación.

**Consecuencia:** el sistema no emite juicio de riesgo hasta que exista una línea base registrada. Mientras tanto, los tres indicadores permanecen apagados.

### 1.2 Cálculo de variaciones

Cada variable se compara con su valor de referencia, con el signo orientado de modo que un valor positivo siempre represente evolución desfavorable.

| Variable | Cálculo | Interpretación del valor positivo |
|---|---|---|
| Nivel | distancia actual menos distancia base | La superficie se alejó del transductor: el nivel bajó |
| Temperatura | temperatura actual menos temperatura base | El ambiente se calentó |
| Humedad | humedad base menos humedad actual | El aire se secó |
| Luminosidad | índice actual menos índice base | La radiación aumentó |

La inversión del orden en el cálculo de la humedad es deliberada: para las demás variables el riesgo aumenta cuando el valor sube, mientras que para la humedad aumenta cuando el valor baja.

### 1.3 Normalización

Las cuatro variaciones se expresan en unidades incompatibles: centímetros, grados Celsius, puntos porcentuales y un índice adimensional. Su combinación directa carece de significado físico.

Cada variación se divide por un **umbral crítico propio**, definido como la magnitud de variación a partir de la cual esa variable individualmente representa condición de riesgo máximo. El resultado se restringe al intervalo entre cero y uno.

```
normalizado = restringir(variación / umbral_crítico, 0, 1)
```

El resultado es una magnitud adimensional que expresa **qué proporción de su propio margen crítico ha consumido cada variable**. Esta transformación es lo que hace posible sumarlas.

| Variable | Umbral crítico | Unidad |
|---|---|---|
| Nivel | 5.0 | cm |
| Temperatura | 6.0 | °C |
| Humedad | 20.0 | puntos porcentuales |
| Luminosidad | 300 | unidades de índice |

Estos valores requieren calibración con datos representativos del sitio de instalación.

### 1.4 Ponderación

Las cuatro variables no tienen el mismo estatus causal frente al problema.

El **nivel de agua** es la variable que el reto pide proteger directamente y constituye la medición del estado del recurso. **Temperatura, humedad y luminosidad** son determinantes de la evapotranspiración potencial, es decir, indicadores de presión sobre ese recurso.

Esta distinción replica la estructura de dos ejes del Índice de Vulnerabilidad al Desabastecimiento Hídrico del IDEAM, que se construye a partir de una matriz de relación entre un indicador de estado del sistema y un indicador de presión sobre él.

```
índice = 0.4 · nivel + 0.2 · temperatura + 0.2 · humedad + 0.2 · luminosidad
```

Los pesos suman la unidad, por lo que el índice permanece acotado entre cero y uno y resulta interpretable como porcentaje de riesgo.

**Declaración metodológica:** el IDEAM no publica una ponderación oficial aplicable a las variables que este prototipo mide, dado que sus indicadores operan sobre precipitación, evapotranspiración y caudal. Los pesos aquí adoptados constituyen un criterio de diseño propio del equipo, fundamentado en la estructura metodológica del Índice de Vulnerabilidad al Desabastecimiento Hídrico y en el papel de la evapotranspiración dentro del Índice de Aridez. No corresponden a una aplicación normativa directa.

### 1.5 Umbral duro de emergencia

Todo esquema de promediado ponderado puede diluir una señal crítica individual dentro del agregado. Si el nivel de agua desciende drásticamente mientras las condiciones meteorológicas son favorables, el índice compuesto podría permanecer por debajo del umbral de alerta crítica.

Para evitar este modo de falla, un descenso de nivel superior a ocho centímetros respecto a la línea base **fuerza el estado crítico de forma inmediata**, con precedencia sobre el resultado del índice.

**Criterio:** ninguna decisión de seguridad debe depender exclusivamente de un promedio.

### 1.6 Decisión de estado

```mermaid
flowchart TD
    A[Inicio de evaluación] --> B{¿Hay línea base<br/>registrada?}
    B -->|No| C[Estado: sin calibrar<br/>Indicadores apagados]
    B -->|Sí| D[Calcular las cuatro variaciones]
    D --> E[Normalizar cada una a escala 0-1]
    E --> F[Aplicar pesos y sumar]
    F --> G{¿Descenso de nivel<br/>mayor a 8 cm?}
    G -->|Sí| H[Estado: crítico]
    G -->|No| I{¿Índice mayor<br/>o igual a 0.6?}
    I -->|Sí| H
    I -->|No| J{¿Índice mayor<br/>o igual a 0.3?}
    J -->|Sí| K[Estado: alerta]
    J -->|No| L[Estado: normal]
```

---

## 2. Déficit de presión de vapor

### 2.1 Fundamento científico

El **Déficit de Presión de Vapor** es la magnitud que la agrometeorología emplea para cuantificar la capacidad del aire de recibir vapor de agua, es decir, la fuerza que impulsa la evaporación y la evapotranspiración.

Representa la diferencia entre la cantidad máxima de vapor que el aire podría contener a una temperatura determinada y la cantidad que realmente contiene.

| Condición del aire | Déficit | Demanda evaporativa |
|---|---|---|
| Frío y húmedo | Bajo | Menor |
| Caliente y seco | Alto | Mayor |

**Relación con el método de referencia:** el déficit de presión de vapor constituye el término aerodinámico de la ecuación de Penman-Monteith, método estándar de la Organización de las Naciones Unidas para la Alimentación y la Agricultura para estimar la evapotranspiración de referencia.

El prototipo no calcula una evapotranspiración de referencia completa, dado que no dispone de mediciones de velocidad del viento ni de radiación calibrada. Emplea uno de sus componentes físicamente relevantes.

### 2.2 Cálculo

El cálculo emplea la ecuación de Tetens, ampliamente utilizada por su precisión y simplicidad.

**Presión de vapor de saturación**, en kilopascales:

```
es = 0.6108 · exp( (17.27 · T) / (T + 237.3) )
```

donde T es la temperatura del aire en grados Celsius.

**Presión de vapor actual**, en kilopascales:

```
ea = es · (HR / 100)
```

donde HR es la humedad relativa en porcentaje.

**Déficit de presión de vapor**, en kilopascales:

```
VPD = es − ea
```

### 2.3 Interpretación

Los siguientes rangos corresponden a los utilizados habitualmente en manejo de cultivos y ambientes controlados.

| Déficit (kPa) | Condición |
|---|---|
| Menor a 0.4 | Aire casi saturado, evaporación muy baja |
| 0.4 a 0.8 | Evaporación baja |
| 0.8 a 1.2 | Rango moderado |
| 1.2 a 1.6 | Demanda evaporativa alta |
| Mayor a 1.6 | Demanda evaporativa muy alta, compatible con estrés hídrico severo |

**Valor diferencial de esta evaluación:** a diferencia del índice por variación, cuyos umbrales fueron definidos por criterio del equipo, los umbrales de 1.2 y 1.6 kilopascales provienen de la literatura agrometeorológica. Esta es la única componente del sistema cuyos valores de decisión cuentan con respaldo externo.

### 2.4 Índice de demanda evaporativa

El sistema presenta adicionalmente un valor porcentual derivado del déficit, con un ajuste menor por radiación.

```
índice = restringir(VPD / 1.6, 0, 1) · 100 + aporte_radiación
```

donde el aporte por radiación contribuye hasta diez puntos porcentuales adicionales, proporcionalmente al índice de luminosidad.

**Criterio del ajuste por radiación:** la evaporación no depende únicamente de qué tan seco esté el aire, sino también de la energía disponible para el cambio de fase. La radiación solar aporta esa energía y constituye el otro término real de la ecuación de Penman-Monteith. Se incorpora como ajuste menor y no como componente de peso equivalente, dado que el déficit de presión de vapor es el fundamento físico principal y el índice de luminosidad no está calibrado en unidades de irradiancia.

**Precisión terminológica:** este valor se denomina **índice de demanda evaporativa** y no probabilidad de evaporación. No representa una probabilidad estadística de que ocurra evaporación, sino qué tan intensas son las condiciones atmosféricas que pueden favorecerla.

### 2.5 Precedencia sobre el índice por variación

Cuando el déficit supera los umbrales establecidos, la señalización correspondiente **tiene precedencia** sobre la del índice por variación mientras la condición se mantenga.

| Condición | Señalización |
|---|---|
| Déficit mayor o igual a 1.6 kPa | Indicador rojo intermitente y alarma sonora |
| Déficit mayor o igual a 1.2 kPa | Indicador amarillo intermitente |
| Déficit por debajo de 1.2 kPa | Señalización estable según el índice por variación |

**Justificación de la precedencia:** una demanda evaporativa severa constituye una condición de riesgo aunque el nivel de agua todavía no haya descendido, dado que anticipa la pérdida futura. El sistema privilegia la advertencia anticipada sobre la constatación del hecho consumado.

**Distinción perceptual:** la señalización intermitente diferencia visualmente ambos orígenes. Un indicador estable comunica un estado del recurso; uno intermitente comunica una condición atmosférica que lo amenaza.

---

## 3. Índice de sequía por periodo

### 3.1 Fundamento

Una sequía es un fenómeno de escala temporal larga. Declararla a partir de una lectura instantánea, o incluso de un único periodo de condiciones adversas, generaría falsos positivos ante la variabilidad meteorológica ordinaria.

Esta evaluación opera sobre **promedios acumulados por periodo**, almacenados de forma persistente, y exige la persistencia de condiciones adversas durante periodos consecutivos.

### 3.2 Formulación

A diferencia del índice por variación, que pondera magnitudes normalizadas, esta evaluación emplea **condiciones booleanas ponderadas**.

```
índice = 0.4 · N + 0.2 · H + 0.2 · T + 0.1 · P + 0.1 · L
```

donde cada término toma valor uno cuando la condición se cumple y cero cuando no.

| Término | Condición | Peso |
|---|---|---|
| N | El nivel presenta tendencia descendente respecto al periodo anterior | 40 % |
| H | Humedad relativa promedio por debajo del umbral | 20 % |
| T | Temperatura promedio por encima del umbral | 20 % |
| P | Presión alta y con variación reducida | 10 % |
| L | Índice de luminosidad promedio elevado | 10 % |

**Criterio de la formulación booleana:** sobre promedios de periodo, la pregunta relevante no es cuánto se excedió un umbral sino si el régimen del periodo fue o no de condición adversa. La magnitud instantánea ya está capturada por el índice en tiempo real.

**Criterio del peso mayor al nivel:** el nivel de agua es la única variable que permite observar directamente una tendencia de disminución del recurso hídrico. Las demás son indicadores de las condiciones que la favorecen.

### 3.3 Incorporación de la presión atmosférica

Esta evaluación incorpora una variable ausente en el índice en tiempo real: la presión atmosférica alta y estable.

**Fundamento:** esta condición se asocia a sistemas anticiclónicos, que suprimen la formación de nubes y prolongan los periodos sin precipitación. Su peso es bajo por tratarse de un indicador indirecto, pero su inclusión aporta información sobre la **persistencia esperada** del régimen seco, dimensión que ninguna otra variable del sistema captura.

**Criterio de la doble condición:** la presión debe ser simultáneamente alta y estable. Una presión alta con variación amplia no indica un sistema anticiclónico establecido sino un régimen cambiante.

**Calibración por altitud:** el umbral de presión debe ajustarse a la altitud del sitio de instalación. Las mediciones del prototipo registran valores en torno a 754 hPa, sustancialmente por debajo del valor de referencia a nivel del mar de 1013 hPa. Un umbral tomado de literatura general resultaría inaplicable.

### 3.4 Confirmación multiperiodo

El sistema recorre el histórico en orden cronológico, calcula el índice de cada periodo válido y cuenta la mayor cantidad de periodos consecutivos que superaron el umbral.

La alerta de sequía de largo plazo se activa cuando esa cuenta alcanza el número de periodos consecutivos establecido como requisito.

**Criterio:** una única desviación no constituye un régimen. Exigir persistencia distingue una variación momentánea del ambiente de una condición sostenida que representa riesgo real.

### 3.5 Modo de simulación acelerada

Dado que la escala temporal del fenómeno es incompatible con la duración de una demostración, el sistema incorpora una rutina que toma un conjunto reducido de lecturas reales y aplica sobre ellas la misma formulación.

El operador controla el ritmo de captura mediante el pulsador, lo que permite modificar deliberadamente las condiciones entre muestras para observar el efecto sobre el resultado.

**Alcance de esta rutina:** verifica la corrección funcional del algoritmo, no su adecuación a la dinámica real del fenómeno. Es una herramienta de demostración y depuración, no de validación.

---

## 4. Integración de las tres evaluaciones

```mermaid
flowchart TD
    SENS["Lecturas de los transductores"]

    SENS --> R1["Índice por variación<br/>Contra línea base registrada"]
    SENS --> R2["Déficit de presión de vapor<br/>Ecuación de Tetens"]
    SENS --> R3["Acumulación por periodo<br/>Promedios persistentes"]

    R3 --> R3B["Índice de sequía<br/>Condiciones booleanas"]
    R3B --> R3C["Conteo de periodos<br/>consecutivos adversos"]

    R1 --> DEC{"Decisión de<br/>señalización"}
    R2 --> DEC
    R3C --> ALERTA["Alerta de sequía<br/>de largo plazo"]

    DEC -->|Déficit alto| INT["Señalización<br/>intermitente"]
    DEC -->|Déficit normal| EST["Señalización<br/>estable"]
```

### Resumen de precedencias

| Prioridad | Condición | Resultado |
|---|---|---|
| 1 | Sin línea base registrada | Indicadores apagados |
| 2 | Déficit mayor o igual a 1.6 kPa | Rojo intermitente y alarma |
| 3 | Déficit mayor o igual a 1.2 kPa | Amarillo intermitente |
| 4 | Descenso de nivel mayor a 8 cm | Rojo estable y alarma |
| 5 | Índice por variación mayor o igual a 0.6 | Rojo estable y alarma |
| 6 | Índice por variación mayor o igual a 0.3 | Amarillo estable |
| 7 | Ninguna de las anteriores | Verde estable |

---

## 5. Limitación metodológica

El prototipo no debe presentarse como un instrumento capaz de declarar oficialmente una sequía meteorológica.

No incorpora mediciones de precipitación acumulada, humedad del suelo, velocidad del viento, radiación solar calibrada ni evapotranspiración real, ni calcula índices meteorológicos estandarizados.

**Formulación correcta del alcance del sistema:** identifica condiciones ambientales y tendencias hídricas compatibles con un aumento del riesgo de sequía.

**Formulación incorrecta:** demuestra que existe una sequía meteorológica.

El índice de sequía implementado debe entenderse como un **score experimental de riesgo**, no como una declaración con validez meteorológica formal.

Esta distinción se considera parte integral de la documentación del diseño y no una salvedad accesoria.

---

## 6. Parámetros de calibración

Todos los valores de decisión se encuentran agrupados al inicio del archivo de firmware.

### Índice por variación

| Parámetro | Función |
|---|---|
| Umbral crítico de nivel | Techo de normalización de la variación de nivel |
| Umbral crítico de temperatura | Techo de normalización de la variación térmica |
| Umbral crítico de humedad | Techo de normalización de la variación de humedad |
| Umbral crítico de luminosidad | Techo de normalización de la variación de luz |
| Umbral de emergencia | Descenso que fuerza estado crítico inmediato |
| Pesos de las cuatro variables | Ponderación relativa en el índice |
| Umbral de alerta | Frontera entre estado normal y alerta |
| Umbral crítico | Frontera entre alerta y estado crítico |

### Déficit de presión de vapor

| Parámetro | Función |
|---|---|
| Umbral alto | Frontera de demanda evaporativa alta |
| Umbral muy alto | Frontera de demanda evaporativa severa |
| Referencia de luminosidad | Escala del aporte por radiación |
| Factor de aproximación luminosa | Conversión del índice a unidades aproximadas |

### Índice de sequía por periodo

| Parámetro | Función |
|---|---|
| Umbral de humedad baja | Condición de aire seco |
| Umbral de temperatura alta | Condición de calor |
| Umbral de presión alta | Condición anticiclónica |
| Rango de estabilidad de presión | Variación máxima admisible |
| Umbral de luminosidad alta | Condición de radiación elevada |
| Umbral de descenso entre periodos | Variación mínima para considerar tendencia |
| Umbral del índice | Frontera de periodo adverso |
| Periodos consecutivos requeridos | Persistencia exigida para declarar alerta |
| Duración del periodo | Escala temporal de acumulación |

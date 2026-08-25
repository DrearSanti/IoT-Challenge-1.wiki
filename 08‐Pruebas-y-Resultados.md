# 08 - Pruebas y Resultados

Esta página documenta la configuración experimental empleada, los resultados obtenidos durante la validación del prototipo y su análisis.

---

## 1. Estrategia de validación

La validación se ejecutó siguiendo una estrategia de **integración incremental**. Cada componente se incorporó al montaje y se validó de forma aislada antes de anexar el siguiente, manteniendo en todo momento un sistema en estado funcional conocido.

La justificación es de diagnóstico: ante una falla en un montaje con seis componentes integrados simultáneamente, el espacio de causas posibles es amplio. Ante una falla inmediatamente posterior a la incorporación de un único elemento, la causa está acotada a ese elemento y a las conexiones manipuladas para instalarlo.

**Orden de integración ejecutado:**

1. Pantalla por bus I2C
2. Sensor meteorológico compartiendo el bus con la pantalla
3. Transductor ultrasónico sobre pines digitales
4. Transductor de luminosidad sobre pines digitales
5. Pulsadores e interfaz de menú
6. Indicadores luminosos, alarma sonora y lógica de evaluación

---

## 2. Configuración experimental

### 2.1 Instrumentación y entorno

| Elemento | Descripción |
|---|---|
| Plataforma de desarrollo | Arduino IDE sobre Windows |
| Interfaz de programación | USB, puerto serial virtual |
| Instrumento de traza | Monitor serial a 9600 baudios |
| Entorno de prueba | Interior con iluminación controlada y fuente de luz auxiliar |
| Instrumento de verificación eléctrica | Multímetro en modo continuidad |

### 2.2 Montaje experimental para la variable de nivel

La validación del transductor ultrasónico requirió un recipiente que permitiera generar variaciones controladas y reversibles del nivel de agua.

Se empleó un **recipiente cilíndrico cerrado con tapa**, sobre la cual se practicó una perforación para el paso del transductor. La extracción y reposición de volumen se realiza mediante una **jeringa acoplada a una manguera flexible** que alcanza el fondo del recipiente.

<p align="center">
  <img src="[Completar: pegar aquí la URL que genera GitHub al subir la foto del balde con la jeringa]" width="380" alt="Montaje experimental para la variable de nivel">
</p>

<p align="center"><em>Montaje experimental empleado para generar variaciones controladas del nivel de agua. La jeringa acoplada a la manguera permite extraer o reponer volumen sin abrir el recipiente, produciendo descensos de magnitud conocida y reversibles.</em></p>

**Criterios de este montaje:**

El recipiente cerrado reproduce la condición de un reservorio con tapa, en el que el transductor mide desde arriba sin contacto con el agua.

La extracción mediante jeringa permite **descensos de volumen conocido y controlado**, a diferencia del vaciado por vertido, que produce variaciones difíciles de cuantificar.

La reversibilidad del procedimiento permite repetir la prueba sin necesidad de rellenar el recipiente entre ensayos.

### 2.3 Programas de diagnóstico desarrollados

Se desarrollaron programas específicos de validación, independientes del firmware principal, para aislar el comportamiento de cada subsistema.

| Programa | Propósito |
|---|---|
| Escáner de bus I2C | Recorrido del espacio de direcciones para identificar dispositivos presentes |
| Prueba de pantalla | Validación de escritura, cobertura de las treinta y dos posiciones, refresco y control de retroiluminación |
| Prueba de pantalla y sensor meteorológico | Verificación de coexistencia de dos dispositivos en el bus compartido |
| Prueba de transductor ultrasónico | Medición de distancia con discriminación de zona ciega |
| Prueba de transductor de luminosidad | Lectura de ancho de pulso e índice, con representación gráfica en la traza |

### 2.4 Protocolo de estimulación de variables

Dado que la fenomenología objetivo opera en escalas temporales incompatibles con el periodo de desarrollo, se definió un protocolo de estimulación artificial de cada variable.

| Variable | Método de estimulación | Efecto esperado |
|---|---|---|
| Nivel de agua | Extracción de volumen mediante la jeringa | Incremento de la distancia medida |
| Temperatura | Aproximación de fuente de calor al sensor | Incremento respecto a la línea base |
| Humedad relativa | Variación asociada a la fuente de calor | Descenso respecto a la línea base |
| Radiación | Aproximación u oclusión de una fuente luminosa | Variación del índice de luminosidad |

---

## 3. Resultados

### 3.1 Secuencia de arranque

El sistema presenta el mensaje de inicialización mientras ejecuta la configuración de periféricos.

<p align="center">
  <img src="[Completar: URL de la foto del LCD mostrando Iniciando...]" width="400" alt="Pantalla durante la secuencia de arranque">
</p>

<p align="center"><em>Pantalla durante la secuencia de inicialización, previa al autodiagnóstico de transductores.</em></p>

### 3.2 Autodiagnóstico de transductores

Concluida la inicialización, el sistema presenta el resultado de la detección de cada transductor.

<p align="center">
  <img src="[Completar: URL de la foto del LCD mostrando BME:OK AJ:OK TCS:OK]" width="400" alt="Resultado del autodiagnóstico de transductores">
</p>

<p align="center"><em>Resultado del autodiagnóstico. Los tres transductores fueron detectados correctamente en el arranque.</em></p>

**Resultado:** los tres transductores responden satisfactoriamente. Esta verificación se ejecuta en cada encendido y permite identificar una falla de conexión sin recurrir al monitor serial.

### 3.3 Validación del bus I2C

**Resultado del escáner de direcciones:**

| Dirección detectada | Dispositivo identificado |
|---|---|
| 0x27 | Expansor de la pantalla |
| 0x76 | Sensor meteorológico |

Se confirmó que ambos dispositivos coexisten sobre el par de líneas compartido sin conflicto de direccionamiento, validando la decisión de arquitectura de compartir el bus.

### 3.4 Validación del sensor meteorológico

<p align="center">
  <img src="[Completar: URL de la foto del LCD mostrando Temp y Hum]" width="400" alt="Lectura de temperatura y humedad">
</p>

<p align="center"><em>Lectura simultánea de temperatura y humedad relativa en condiciones de interior.</em></p>

<p align="center">
  <img src="[Completar: URL de la foto del LCD mostrando Presion]" width="400" alt="Lectura de presión atmosférica">
</p>

<p align="center"><em>Lectura de presión atmosférica. El valor registrado corresponde a la altitud del sitio de medición.</em></p>

**Valores registrados en una medición de referencia:**

| Variable | Valor | Unidad |
|---|---|---|
| Temperatura | 21.7 | °C |
| Humedad relativa | 59.9 | % |
| Presión atmosférica | 754.6 | hPa |

**Observación sobre la presión atmosférica.** El valor registrado se sitúa aproximadamente doscientos sesenta hectopascales por debajo del valor de referencia a nivel del mar de 1013 hPa. Este comportamiento es correcto y esperado: la altitud de la región implica una presión atmosférica local sustancialmente menor.

Esta observación tiene consecuencia directa sobre el diseño: **cualquier umbral basado en presión debe calibrarse contra el valor local**, no contra el valor de referencia estándar. Un umbral tomado de literatura general resultaría inaplicable.

### 3.5 Validación del transductor ultrasónico

<p align="center">
  <img src="[Completar: URL de la foto del LCD mostrando Distancia]" width="400" alt="Lectura de distancia">
</p>

<p align="center"><em>Lectura de distancia entre el transductor y la superficie reflectante.</em></p>

**Confirmación experimental de la zona ciega.** Se comprobó que a distancias inferiores a aproximadamente veinticinco centímetros el transductor devuelve lecturas nulas o erráticas.

Este comportamiento corresponde a una limitación física del transductor y no a una falla de implementación. La validación por rango incorporada en el firmware descarta correctamente estas lecturas, presentando la indicación de ausencia de lectura en lugar de un valor numéricamente plausible pero falso.

**Consecuencia sobre el diseño mecánico:** este hallazgo obliga a montar el transductor a una altura superior a la que sugeriría la intuición sobre la superficie del agua en su nivel máximo.

| Distancia real (cm) | Distancia medida (cm) | Desviación |
|---|---|---|
| [Completar con las mediciones contrastadas contra cinta métrica] | | |

### 3.6 Validación del transductor de luminosidad

<p align="center">
  <img src="[Completar: URL de la foto del LCD mostrando Indice de luz]" width="400" alt="Lectura del índice de luminosidad">
</p>

<p align="center"><em>Lectura del índice de luminosidad en condiciones de iluminación de interior.</em></p>

**Valores registrados en distintas condiciones:**

| Condición | Índice registrado | Ancho de pulso implícito |
|---|---|---|
| Iluminación de interior | 66666 | 15 µs |
| Iluminación de interior | 71428 | 14 µs |
| Configuración inicial, escala al cien por ciento | 142857 | 7 µs |

**Hallazgo sobre la resolución del método de medición.** Los tres valores registrados corresponden exactamente al cociente de un millón entre un número entero pequeño de microsegundos.

Esto evidencia que la medición opera cerca del **límite de resolución temporal del microcontrolador**, que mide el ancho de pulso en microsegundos enteros. La consecuencia es que entre catorce y quince microsegundos el índice presenta un salto de aproximadamente cinco mil unidades, sin valores intermedios posibles.

**Interpretación:** el sistema distingue correctamente entre condiciones de sombra e iluminación intensa, pero la resolución se vuelve gruesa en el extremo superior del rango. Esta limitación se documentó como restricción técnica identificada y no compromete la detección de variaciones significativas, que es el uso que la lógica de evaluación hace de esta variable.

**Efecto de la configuración de escala.** La configuración inicial establecía la escala de frecuencia al cien por ciento, produciendo pulsos tan cortos que la medición resultaba no confiable. La reconfiguración al veinte por ciento alargó los pulsos y permitió lecturas estables. El diagnóstico completo se documenta en la página de problemas y soluciones.

### 3.7 Cálculo del déficit de presión de vapor

A partir de los valores registrados de temperatura y humedad relativa, el sistema calcula el déficit de presión de vapor mediante la ecuación de Tetens.

| Magnitud | Valor | Unidad |
|---|---|---|
| Temperatura | 21.7 | °C |
| Humedad relativa | 59.9 | % |
| Presión de vapor de saturación | 2.60 | kPa |
| Presión de vapor actual | 1.56 | kPa |
| **Déficit de presión de vapor** | **1.04** | **kPa** |

**Interpretación:** el valor obtenido se sitúa en el rango moderado, por debajo del umbral de demanda evaporativa alta de 1.2 kPa. En consecuencia, el sistema mantiene la señalización estable correspondiente al índice por variación, sin activar la señalización intermitente.

Este resultado es coherente con las condiciones de interior en que se realizó la medición: temperatura moderada y humedad relativa cercana al sesenta por ciento no constituyen una condición de demanda evaporativa elevada.

### 3.8 Validación de la interfaz de usuario

| Prueba | Resultado |
|---|---|
| Apertura del menú desde rotación automática | Satisfactorio |
| Ciclado de opciones mediante pulsación breve | Satisfactorio |
| Selección mediante pulsación sostenida | Satisfactorio |
| Retroceso de nivel mediante el segundo pulsador | Satisfactorio |
| Actualización en vivo de la variable seleccionada | Satisfactorio |
| Registro de línea base y confirmación en pantalla | Satisfactorio |
| Navegación del histórico por periodo y subpágina | Satisfactorio |
| Alternancia entre las vistas de demanda evaporativa | Satisfactorio |

**Observación sobre la ergonomía.** Los pulsadores quedaron retraídos respecto a la superficie exterior de la carcasa, lo que exige introducir parcialmente el dedo para accionarlos. Esta condición no afecta la funcionalidad pero sí la comodidad de uso, y se documenta como corrección propuesta para una versión posterior.

---

## 4. Análisis de resultados

### 4.1 Sobre la arquitectura de muestreo

La transición de una arquitectura basada en esperas bloqueantes a una basada en temporizadores independientes produjo una mejora cuantificable en la frecuencia efectiva de muestreo del transductor de nivel, pasando de aproximadamente una lectura cada doce segundos a más de seis lecturas por segundo.

Este resultado valida el criterio de desacoplar la frecuencia de adquisición de la frecuencia de visualización. La consecuencia funcional es directa: la detección de un descenso abrupto de nivel depende de la densidad temporal del muestreo.

El límite inferior del intervalo no está determinado por la capacidad de procesamiento sino por la física del transductor: intervalos menores generan solapamiento entre ecos sucesivos.

### 4.2 Sobre la lógica de fusión

La transición desde un conteo binario de condiciones activas hacia un índice ponderado y normalizado corrigió una deficiencia identificada durante las pruebas. Bajo el esquema de conteo, una variable ligeramente por encima de su umbral y una variable ampliamente excedida contribuían de forma idéntica al juicio de riesgo, descartando la información de magnitud.

El índice ponderado preserva esa información: una variable que ha consumido el noventa por ciento de su margen crítico aporta al score una contribución nueve veces mayor que una que ha consumido el diez por ciento.

La incorporación del umbral duro de emergencia atiende un modo de falla inherente a cualquier esquema de promediado: la dilución de una señal crítica individual dentro de un agregado.

### 4.3 Sobre la incorporación del déficit de presión de vapor

El cálculo del déficit sobre datos reales produjo un valor coherente con las condiciones ambientales observadas, lo que confirma la correcta implementación de la ecuación.

El valor diferencial de esta componente es que sus umbrales de decisión provienen de la literatura agrometeorológica, a diferencia de los demás umbrales del sistema, definidos por criterio del equipo. Es la única parte del sistema cuyos valores de decisión cuentan con respaldo externo.

### 4.4 Sobre la línea base configurable

La decisión de evaluar variaciones respecto a una referencia registrada por el operador, en lugar de umbrales absolutos preconfigurados, resultó ser la más consecuente del diseño.

Su ventaja es la portabilidad: el mismo firmware opera correctamente en sitios con condiciones normales distintas sin requerir recompilación. La observación registrada de presión atmosférica confirma la pertinencia de este enfoque, dado que un umbral absoluto tomado de literatura general habría resultado inaplicable en el sitio de medición.

Su contrapartida es la dependencia de un acto humano correcto. Si el operador registra la línea base bajo condiciones ya anómalas, el sistema calibra su referencia sobre un estado degradado. Esta limitación no fue mitigada en la versión actual.

### 4.5 Sobre la resolución del transductor de luminosidad

El hallazgo de que las lecturas corresponden a cocientes exactos de un millón entre enteros pequeños constituye evidencia directa de que la medición opera cerca del límite de resolución del método empleado.

Este resultado no invalida el uso de la variable, dado que la lógica de evaluación la emplea para detectar variaciones significativas y no para determinar magnitudes precisas. Sí establece un límite al alcance de las afirmaciones que el sistema puede sustentar sobre esta variable.

### 4.6 Estado de cumplimiento por requisito del enunciado

| Requisito | Estado | Observación |
|---|---|---|
| Microcontrolador distinto de computador de placa única | Cumplido | Arduino UNO R3 |
| Medición de nivel de agua | Cumplido | Con validación de rango por zona ciega |
| Medición de temperatura | Cumplido | Sensor meteorológico integrado |
| Medición de humedad relativa | Cumplido | Sensor meteorológico integrado |
| Medición de presión atmosférica | Cumplido | Incorporada en la evaluación por periodo |
| Medición de radiación solar | Cumplido con limitación | Índice relativo sin calibración en unidades de irradiancia |
| Lógica de fusión multivariable | Cumplido | Tres evaluaciones sobre fundamentos distintos |
| Visualización de variables en tiempo real | Cumplido | Rotación automática y consulta individual |
| Alarma física de notificación in situ | Cumplido | Alarma sonora acoplada al indicador crítico |
| Operación sin red de comunicaciones | Cumplido | Toda la lógica reside en el microcontrolador |

### 4.7 Limitaciones de la validación ejecutada

La validación se realizó mediante estimulación artificial de variables en entorno controlado. **No se validó contra un evento real de descenso de nivel por sequía**, lo cual es consecuencia directa de la restricción temporal del reto.

Los umbrales configurados corresponden a valores de partida ajustados para producir respuesta observable bajo el protocolo descrito. No constituyen umbrales validados contra fenomenología real.

La validación de la lógica de tendencia multiperiodo se ejecutó mediante compresión artificial de la escala temporal. Esta aproximación verifica la corrección funcional del algoritmo, no su adecuación a la dinámica real del fenómeno.

Las lecturas no fueron contrastadas contra instrumentos de referencia calibrados, por lo que el protocolo verifica que los transductores responden, pero no que sus valores sean correctos en términos absolutos.

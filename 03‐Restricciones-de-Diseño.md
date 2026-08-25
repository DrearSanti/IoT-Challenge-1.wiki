# 03 - Restricciones de Diseño

La identificación explícita de restricciones constituye el punto de partida del diseño. Cada decisión técnica documentada en las páginas siguientes responde a una o varias de las limitaciones descritas aquí, y no a una preferencia arbitraria.

Las restricciones se agrupan en seis dimensiones.

---

## 1. Restricciones técnicas

| Restricción | Origen | Impacto en el diseño |
|---|---|---|
| Prohibición de computadores de placa única | Enunciado del reto | Se seleccionó un microcontrolador Arduino UNO R3 con procesador ATmega328P de 8 bits, en lugar de una plataforma con sistema operativo |
| Ausencia de red de comunicaciones | Enunciado del reto | Toda la lógica de decisión reside en el microcontrolador; la alerta se emite por periféricos conectados directamente, sin capa de transporte |
| Memoria de datos limitada | Arquitectura del ATmega328P | El dispositivo cuenta con 2 KB de SRAM. La interfaz de usuario basada en texto compite por este recurso con la lógica de aplicación |
| Memoria de programa limitada | Arquitectura del ATmega328P | 32 KB de Flash, parcialmente ocupados por el gestor de arranque. Se priorizó código compacto y se evitaron librerías de propósito general innecesarias |
| Cantidad de pines disponibles | Formato de la placa | 14 pines digitales, de los cuales dos están reservados para la comunicación serial. Esta limitación condicionó la selección de interfaces y el número de elementos de entrada |
| Interfaces heterogéneas de los sensores | Naturaleza de los componentes | El sensor ultrasónico opera por disparo y eco; el sensor de luz entrega frecuencia de pulsos; el sensor meteorológico usa bus I2C. No existe una rutina de lectura común |
| Zona ciega del sensor ultrasónico | Física del transductor | El AJ-SR04M no produce lecturas válidas por debajo de aproximadamente 25 cm, valor considerablemente mayor al de transductores más comunes |
| Frecuencia máxima de disparo del ultrasónico | Física de la propagación acústica | Disparos demasiado seguidos generan solapamiento entre el eco de un pulso y la emisión del siguiente, produciendo lecturas cruzadas |
| Ausencia de reloj de tiempo real | Formato de la placa | La referencia temporal se basa en el contador de milisegundos desde el arranque, que se reinicia ante corte de energía |
| Ausencia de sensor de radiación calibrado | Disponibilidad y costo | La entrada de radiación solar se implementa mediante un transductor de intensidad luminosa que entrega un índice relativo, no una medición en unidades físicas. Durante la validación en laboratorio la variación de esta entrada se genera mediante una fuente luminosa controlada, no mediante radiación solar directa |
| Resolución del transductor de luminosidad | Método de medición por ancho de pulso | El microcontrolador mide el ancho del pulso en microsegundos enteros. En condiciones de alta iluminación los pulsos son suficientemente cortos como para que la resolución se vuelva gruesa, produciendo saltos discretos en el índice en lugar de una escala continua |

### Consecuencias de mayor alcance

Dos de estas restricciones tuvieron efecto más allá del subsistema que las origina.

La **zona ciega del sensor ultrasónico** no es únicamente una limitación de firmware. Impone que el transductor se monte a una altura superior a la que sugeriría la intuición sobre la superficie del agua en su nivel máximo, condicionando el diseño mecánico de la estructura de soporte.

La **limitación de pines** determinó que la interfaz de usuario dispusiera de únicamente dos elementos de entrada. Esto obligó a un esquema de navegación basado en discriminación temporal entre pulsación breve y sostenida, en lugar de un teclado con teclas dedicadas por función.

---

## 2. Restricciones económicas

El enunciado establece explícitamente el bajo costo como requisito, orientando la solución a un despliegue comunitario en zonas rurales sin financiación institucional.

### Costo de los componentes

| Componente | Costo aproximado (COP) |
|---|---|
| Arduino UNO R3 | [Completar] |
| BME280 | [Completar] |
| AJ-SR04M | [Completar] |
| TCS230 | [Completar] |
| LCD 16x2 con backpack I2C | [Completar] |
| Buzzer activo | [Completar] |
| LEDs, resistencias y pulsadores | [Completar] |
| Protoboard y cableado | [Completar] |
| **Total** | **[Completar]** |

### Decisiones condicionadas por el costo

La restricción económica no operó como un límite superior abstracto, sino que determinó decisiones concretas.

Se descartó el uso de un **piranómetro calibrado** para la medición de radiación solar en favor de un transductor de intensidad luminosa de bajo costo. Esta sustitución reduce el costo del subsistema en aproximadamente un orden de magnitud, a cambio de que la medición resultante sea un índice relativo y no un valor en unidades físicas comparable con estaciones meteorológicas certificadas.

Esta decisión tiene una consecuencia adicional sobre el protocolo de validación: al no disponer de una medición en unidades de irradiancia, la verificación de la respuesta del sistema ante variaciones de radiación se realizó mediante una fuente luminosa controlada. Este procedimiento valida que la lógica reacciona ante cambios en la entrada, pero no que la magnitud de esa reacción corresponda a un nivel de irradiancia determinado.

Se descartó el uso de un **sensor de nivel de tipo sumergible o piezométrico** en favor de un transductor ultrasónico. Además del costo, esta decisión tiene la ventaja de no requerir contacto con el agua, lo que reduce el mantenimiento y elimina un modo de falla por corrosión.

Se optó por **almacenamiento en la memoria interna** del microcontrolador en lugar de un módulo de tarjeta de memoria, aceptando la limitación de capacidad a cambio de eliminar un componente.

---

## 3. Restricciones regulatorias

El sistema se concibe como una herramienta comunitaria de alerta temprana y no como un instrumento de medición oficial. Esta distinción tiene consecuencias regulatorias directas que deben declararse explícitamente.

### Limitaciones de uso de los datos

Los datos generados por el prototipo **no pueden sustituir** la información de la red de referencia nacional del IDEAM para efectos de declaratoria de emergencia, asignación de recursos o toma de decisiones administrativas.

El prototipo no cuenta con **certificación metrológica** ni con trazabilidad de calibración conforme a los requisitos aplicables a instrumentos de medición ambiental oficial. Sus lecturas son indicativas.

### Alineación metodológica

El diseño de la lógica de fusión se alinea conceptualmente con la metodología del Sistema de Indicadores Hídricos del IDEAM, en particular con la estructura del Índice de Vulnerabilidad al Desabastecimiento Hídrico, que combina indicadores mediante una relación estructurada en lugar de una agregación plana.

Esta alineación es de **criterio metodológico y no de cumplimiento normativo**. El IDEAM no publica una ponderación oficial aplicable a las variables que este prototipo mide, dado que sus indicadores operan sobre precipitación, evapotranspiración y caudal. La adopción de su estructura constituye una analogía de diseño declarada como tal.

### Marco institucional

El sistema opera dentro del marco de los planes de contingencia sectoriales ordenados por la Gobernación de Cundinamarca ante el Fenómeno de El Niño, en calidad de herramienta complementaria de vigilancia distribuida.

---

## 4. Restricciones de espacio

El montaje debe caber en un encerramiento compacto instalable sobre un punto de almacenamiento a la intemperie. Esto impone condiciones que compiten entre sí.

### Condiciones de ubicación por componente

| Componente | Requisito de ubicación | Conflicto asociado |
|---|---|---|
| Transductor ultrasónico | Elevado sobre la superficie del agua, a distancia superior a su zona ciega | Obliga a una estructura vertical de altura considerable |
| Sensores meteorológicos | Expuestos al aire libre y a la radiación directa | Requieren protección contra precipitación sin bloquear la exposición |
| Sensor de luz | Orientado hacia arriba, sin obstrucciones | Compite con la protección contra lluvia |
| Pantalla y elementos de alerta | Accesibles a la altura de un operador humano | Separados físicamente de la unidad de sensado |
| Microcontrolador y cableado | Protegidos de humedad y radiación | Ubicación intermedia entre ambos grupos |

### Solución adoptada

El prototipo se construyó sobre una carcasa plástica de caja de luz, que resuelve estas condiciones mediante una separación entre interior y exterior en lugar de entre unidades físicamente independientes.

La electrónica de control, incluidos el microcontrolador, la protoboard y el cableado, queda alojada en el interior. Los transductores que requieren contacto con el medio se montan sobre las paredes externas: el sensor meteorológico y el transductor ultrasónico en un costado, y el transductor de luminosidad en la cara inferior. La pantalla, los indicadores y los pulsadores ocupan la tapa frontal.

Esta configuración permite que un único encerramiento cumpla ambos requisitos, con la limitación de que la distancia entre el transductor ultrasónico y la superficie del agua queda condicionada por la longitud del cableado disponible.

La carcasa empleada ofrece un nivel de cierre suficiente para proteger la electrónica frente a salpicaduras y manipulación accidental, pero no constituye un encerramiento estanco. Una versión destinada a exposición prolongada a la intemperie requeriría un sellado adecuado, línea documentada en el trabajo futuro.

---

## 5. Restricciones de escalabilidad

El prototipo actual monitorea un único punto de almacenamiento. La extensión hacia una red de vigilancia distribuida enfrenta tres limitaciones.

**Ausencia de agregación de datos:** La prohibición de redes de comunicación, impuesta por el enunciado, impide consolidar información de múltiples nodos. Cada unidad es funcionalmente autónoma y su información solo es accesible en sitio. Una red de veinte nodos sería, en la práctica, veinte sistemas independientes.

**Capacidad de almacenamiento histórico:** La memoria no volátil del microcontrolador limita la cantidad de periodos que pueden conservarse. El diseño actual emplea un buffer circular de capacidad fija, lo que implica que los registros más antiguos se sobrescriben.

**Disponibilidad de pines para expansión:** La adición de sensores adicionales requeriría recurrir a expansores de puertos o migrar a un microcontrolador de mayor capacidad. El margen actual es de cuatro pines analógicos utilizables como digitales.

### Nota sobre la restricción de comunicaciones

Es pertinente señalar que la ausencia de conectividad es una restricción **impuesta**, no una decisión de diseño del equipo. Fuera del marco del reto, la incorporación de comunicaciones sería la primera línea de extensión, manteniendo la alerta local como capa autónoma y añadiendo la transmisión como funcionalidad adicional y no como dependencia.

---

## 6. Restricciones temporales

El desarrollo se ejecutó dentro del plazo establecido para el Challenge #1, con fecha límite de entrega el 25 de agosto de 2026.

### Incompatibilidad de escalas temporales

La restricción de mayor alcance conceptual del proyecto es que **la fenomenología que el sistema pretende detectar opera en escalas de semanas a meses, mientras que el periodo de desarrollo y validación se midió en días**.

Esta incompatibilidad no admite solución dentro del plazo. Sus consecuencias son tres.

Los **umbrales configurados** en el firmware no han sido validados contra un evento real de sequía. Corresponden a valores de partida ajustados para producir respuesta observable bajo estimulación controlada.

La **validación de la lógica de largo plazo** debió realizarse mediante compresión artificial de la escala temporal. Este procedimiento verifica la corrección funcional del algoritmo, pero no su adecuación a la dinámica real del fenómeno.

No fue posible **caracterizar la variabilidad natural** del sitio de instalación, es decir, establecer empíricamente qué constituye una condición normal antes de definir qué constituye una anomalía.

### Mitigación adoptada

Se implementó una rutina de simulación acelerada que toma un conjunto reducido de lecturas reales espaciadas por segundos y aplica sobre ellas la misma lógica de evaluación de periodo. Esto permite demostrar el funcionamiento del algoritmo sin esperar los ciclos reales, y constituye una mitigación de la restricción, no su resolución.

---

## Síntesis

| Dimensión | Restricción de mayor impacto |
|---|---|
| Técnica | Zona ciega del sensor ultrasónico, con efecto sobre el diseño mecánico |
| Económica | Sustitución de instrumentación calibrada por sensores indicativos |
| Regulatoria | Imposibilidad de uso oficial de los datos por ausencia de certificación |
| Espacio | Requisitos de exposición y protección en conflicto, resueltos mediante separación interior y exterior en una sola carcasa |
| Escalabilidad | Imposibilidad de agregar datos entre nodos sin comunicaciones |
| Temporal | Incompatibilidad entre la escala del fenómeno y el plazo de validación |

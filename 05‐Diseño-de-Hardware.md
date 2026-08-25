# 05 - Diseño de Hardware

Esta página documenta la selección de componentes, el esquema eléctrico completo, los criterios de diseño aplicados y la construcción física del prototipo.

---

## 1. Selección de componentes

### 1.1 Inventario

| Componente | Función en el sistema | Interfaz |
|---|---|---|
| Arduino UNO R3 | Unidad de procesamiento y control | — |
| BME280 | Temperatura, humedad relativa y presión atmosférica | I2C |
| AJ-SR04M | Nivel de agua mediante medición de distancia | Trigger y echo |
| TCS230 | Intensidad luminosa como entrada de radiación | Frecuencia de pulsos |
| LCD 16x2 con expansor PCF8574 | Visualización de variables y navegación | I2C |
| LED verde, amarillo y rojo | Señalización visual del estado de riesgo | Digital |
| Buzzer activo | Alarma sonora en condición crítica | Digital, en paralelo con el indicador rojo |
| Pulsadores | Navegación del menú y registro de muestras | Digital con resistencia interna |
| Resistencias de 220 Ω | Limitación de corriente en los indicadores | — |
| Protoboard | Distribución de alimentación y señales | — |
| Carcasa de caja de luz plástica | Alojamiento y protección del conjunto | — |

### 1.2 Criterios de selección

**Microcontrolador:** el enunciado excluye explícitamente los computadores de placa única. El Arduino UNO R3 ofrece un conjunto de pines suficiente para el número de transductores previsto, alimentación regulada integrada y compatibilidad con las librerías de los sensores seleccionados.

**Sensor meteorológico:** el BME280 integra tres variables en un único módulo con interfaz I2C. Una alternativa con sensores separados habría requerido más pines y más cableado, con menor precisión en temperatura y humedad.

**Transductor de nivel:** se seleccionó un transductor ultrasónico por no requerir contacto con el agua. Esta característica elimina el modo de falla por corrosión y reduce el mantenimiento frente a alternativas sumergibles o piezométricas.

**Transductor de luminosidad:** el TCS230 entrega su lectura como frecuencia de pulsos, lo que evita depender de la conversión analógico-digital y de la calibración de un divisor resistivo. Su función en el sistema es proporcionar la entrada de radiación, con la limitación de entregar un índice relativo y no una medición en unidades de irradiancia.

**Elementos de notificación:** la combinación de pantalla alfanumérica, indicadores luminosos y alarma sonora responde al requisito de notificación in situ establecido en el enunciado, con redundancia entre canales.

---

## 2. Esquema eléctrico

### 2.1 Bus I2C compartido

Dos dispositivos comparten el mismo par de líneas, distinguiéndose por dirección lógica.

| Pin del Arduino | Dispositivos conectados |
|---|---|
| A4 (SDA) | BME280 y expansor del LCD |
| A5 (SCL) | BME280 y expansor del LCD |

| Dispositivo | Dirección |
|---|---|
| Expansor PCF8574 del LCD | 0x27 |
| BME280 | 0x76 |

El firmware intenta ambas direcciones posibles del sensor meteorológico en la inicialización, de modo que el mismo programa opere con módulos de distinta procedencia sin recompilación.

### 2.2 Transductor ultrasónico AJ-SR04M

| Terminal del módulo | Conexión |
|---|---|
| VCC | 5V |
| GND | GND |
| TRIG | D2 |
| ECHO | D3 |

El módulo dispone de un selector de modo de operación que debe permanecer configurado en trigger y echo independientes. En modo serial de un solo conductor el protocolo de comunicación es distinto y el firmware no lo contempla.

### 2.3 Transductor de luminosidad TCS230

| Terminal del módulo | Conexión | Naturaleza |
|---|---|---|
| VCC | 5V | Alimentación |
| GND | GND | Referencia |
| S0 | 5V | Fijo en protoboard |
| S1 | D13 | Controlado por firmware en estado bajo |
| OE | GND | Fijo en protoboard, habilita la salida |
| S2 | D4 | Selección de filtro |
| S3 | D5 | Selección de filtro |
| OUT | D6 | Salida de frecuencia |

**Configuración de escalado:** la combinación de S0 en estado alto y S1 en estado bajo establece la escala de frecuencia al veinte por ciento. Esta configuración alarga los pulsos de salida y los hace medibles de forma confiable por el microcontrolador. La justificación completa de esta decisión se documenta en la página de problemas y soluciones.

**Selección de canal:** la combinación de S2 en estado alto y S3 en estado bajo selecciona el canal sin filtro cromático, que integra el espectro visible completo. Esta es la configuración adecuada para estimar intensidad luminosa total en lugar de composición espectral.

### 2.4 Elementos de notificación

| Componente | Pin | Elemento pasivo |
|---|---|---|
| LED verde | D7 | Resistencia de 220 Ω a GND |
| LED amarillo | D8 | Resistencia de 220 Ω a GND |
| LED rojo | D9 | Resistencia de 220 Ω a GND |
| Buzzer activo | D9 | En paralelo con el indicador rojo, terminal negativo a GND |

### 2.5 Elementos de entrada

| Componente | Pin | Configuración |
|---|---|---|
| Pulsador 1 | D11 | Resistencia interna de elevación, terminal diagonal a GND |
| Pulsador 2 | D12 | Resistencia interna de elevación, terminal diagonal a GND |

Los pulsadores empleados son de cuatro terminales, en los que cada par del mismo lado se encuentra unido de fábrica. La conexión utiliza terminales diagonalmente opuestos, dado que ese par pertenece necesariamente a lados distintos y por tanto conmuta al accionarse.

---

## 3. Mapa de ocupación de pines

| Pin | Asignación | Estado |
|---|---|---|
| D0 (RX) | Comunicación serial | Reservado |
| D1 (TX) | Comunicación serial | Reservado |
| D2 | AJ-SR04M · TRIG | Ocupado |
| D3 | AJ-SR04M · ECHO | Ocupado |
| D4 | TCS230 · S2 | Ocupado |
| D5 | TCS230 · S3 | Ocupado |
| D6 | TCS230 · OUT | Ocupado |
| D7 | LED verde | Ocupado |
| D8 | LED amarillo | Ocupado |
| D9 | LED rojo y buzzer | Ocupado |
| D10 | — | Disponible |
| D11 | Pulsador 1 | Ocupado |
| D12 | Pulsador 2 | Ocupado |
| D13 | TCS230 · S1 | Ocupado |
| A0 a A3 | — | Disponibles |
| A4 (SDA) | Bus I2C | Ocupado |
| A5 (SCL) | Bus I2C | Ocupado |

**Margen de expansión:** cinco pines disponibles, considerando que los cuatro analógicos pueden emplearse como digitales.

---

## 4. Criterios de diseño eléctrico

**Compartición del bus I2C:** dos dispositivos sobre un mismo par de líneas, en lugar de una interfaz paralela que habría consumido seis o más pines adicionales para la pantalla.

**Acoplamiento del buzzer al indicador crítico:** el buzzer comparte el pin del LED rojo en lugar de disponer de uno propio. Esta decisión reserva el canal sonoro exclusivamente para la condición crítica y evita la fatiga de alarma que produciría una señal audible en cada nivel de riesgo. Como consecuencia derivada, el patrón intermitente asociado a la alerta de demanda evaporativa se traslada automáticamente al buzzer, produciendo una señal pulsante que comunica urgencia con mayor eficacia que un tono continuo.

**Limitación de corriente en los indicadores:** cada LED incorpora una resistencia en serie dimensionada para operar dentro del rango nominal del dispositivo y del pin de salida.

**Resistencias internas de elevación en las entradas:** el uso de la configuración de entrada con resistencia interna garantiza un estado lógico definido en los pulsadores en reposo, evitando entradas flotantes susceptibles a captar ruido eléctrico. Esta decisión elimina dos componentes externos.

**Configuración por cableado de parámetros invariantes:** los terminales del transductor de luminosidad que no cambian en tiempo de ejecución se conectan directamente a alimentación o referencia en la protoboard, en lugar de ocupar pines del microcontrolador.

**Distribución por rieles compartidos:** la alimentación se distribuye mediante rieles en la protoboard con un único enlace desde el microcontrolador, reduciendo la cantidad de conexiones a la placa y facilitando la verificación de continuidad.

---

## 5. Construcción física

### 5.1 Selección de la carcasa

Se empleó una **caja de luz plástica** como estructura del prototipo. Los criterios que sustentaron esta elección fueron los siguientes.

El material admite perforación y modificación con herramienta manual, lo que permite adaptar la carcasa a la disposición de los componentes sin requerir fabricación especializada.

Su geometría ofrece superficies planas de tamaño suficiente para instalar la pantalla, los indicadores y los pulsadores en una misma cara accesible al operador.

El grado de cierre que proporciona protege la electrónica interna frente a salpicaduras y manipulación accidental, y reduce la probabilidad de contacto involuntario con elementos externos.

Su volumen interno permite alojar el microcontrolador, la protoboard y el cableado de forma organizada.

**Limitación reconocida:** la carcasa empleada no constituye un encerramiento estanco. Una versión destinada a exposición prolongada a la intemperie requeriría sellado adecuado, línea documentada en el trabajo futuro.

### 5.2 Distribución de componentes

La organización física responde al conflicto entre dos requisitos contrapuestos: los transductores necesitan contacto con el medio, mientras que la electrónica necesita aislamiento de él.

La solución adoptada separa interior y exterior dentro de un mismo encerramiento.

| Ubicación | Componentes |
|---|---|
| Interior | Arduino, protoboard, cableado y buzzer |
| Cara lateral externa | BME280 y transductor ultrasónico |
| Cara inferior externa | Transductor de luminosidad |
| Tapa frontal | Pantalla, indicadores luminosos y pulsadores |

<p align="center">
  <img src="https://github.com/user-attachments/assets/7fe7180a-7674-4fb4-b09b-d270f16c4896" width="380" alt="Vista frontal del prototipo terminado">
</p>

<p align="center"><em>Tapa frontal del prototipo, con los tres indicadores luminosos en la parte superior, la pantalla en el centro y los dos pulsadores de navegación en la parte inferior.</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/d3c5ba38-db80-46b1-b40a-01475d941464" width="430" alt="Cara lateral externa con el BME280 y el transductor ultrasónico, expuesto al aire para medir las condiciones atmosféricas reales.">
</p>

<p align="center"><em>Cara lateral externa. A la izquierda el BME280, expuesto al aire para medir las condiciones atmosféricas reales. A la derecha el transductor ultrasónico, orientado hacia el punto de medición del nivel.</em></p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/e3cc88aa-aac9-4267-8ee9-bf716f5b031a" width="430" alt="*Transductor de luminosidad montado en la cara inferior de la carcasa. Durante la validación en laboratorio, la variación de esta entrada se genera mediante una fuente luminosa controlada.*">
</p>

*Cara lateral externa. A la izquierda el BME280, expuesto al aire para medir las condiciones atmosféricas reales. A la derecha el transductor ultrasónico, orientado hacia el punto de medición del nivel.*

<p align="center">
  <img src="ruta/tcs230-montaje.jpg" width="430" alt="Transductor de luminosidad en la cara inferior">
</p>

*Transductor de luminosidad montado en la cara inferior de la carcasa. Durante la validación en laboratorio, la variación de esta entrada se genera mediante una fuente luminosa controlada.*

### 5.3 Montaje interno

<p align="center">
  <img src="ruta/montaje-interno.jpg" width="380" alt="Interior de la carcasa">
</p>

*Disposición interna: microcontrolador en la parte inferior, protoboard con el cableado de distribución en la parte superior, y buzzer alojado en el costado izquierdo. La densidad del cableado evidencia una de las dificultades constructivas documentadas en la página de problemas y soluciones.*

La distribución interna prioriza el acceso al conector de programación del microcontrolador, dado que el prototipo requiere recarga de firmware durante la etapa de calibración.

---

## 6. Esquemático

<p align="center">
  <img src="esquematico-conexiones.svg" width="820" alt="Esquemático de conexiones del prototipo">
</p>

*Esquemático de conexiones del prototipo. Las líneas en verde azulado corresponden al bus I2C compartido, las rojizas a los transductores sobre pines digitales dedicados, y las ámbar a los elementos de notificación e interacción.*

El esquemático refleja tres características de la arquitectura eléctrica que conviene destacar.

**Convergencia del bus I2C:** el sensor meteorológico y la pantalla no se conectan al microcontrolador por trayectos independientes, sino que ambos convergen sobre el mismo par de líneas. La línea discontinua superior representa esa compartición.

**Confluencia en el pin D9:** el indicador rojo y el buzzer comparten el mismo pin de salida, de modo que ambos elementos responden simultáneamente a la misma señal.

**Configuración por cableado fijo:** los terminales S0 y OE del transductor de luminosidad no se conectan al microcontrolador sino directamente a alimentación y referencia, dado que su valor no cambia en tiempo de ejecución.

---

## 7. Consideraciones para una versión posterior

**Fabricación de carcasa a medida:** una estructura diseñada mediante impresión tridimensional permitiría dimensionar cada alojamiento según el componente correspondiente, mejorar el aprovechamiento del volumen interno y facilitar el desmontaje para mantenimiento.

**Protección ambiental:** la incorporación de juntas, sellos, pasacables y tapas ajustadas reduciría la entrada de agua. Sería conveniente además separar físicamente la zona de transductores expuestos de la zona de electrónica de control.

**Ubicación de los elementos de entrada:** los pulsadores deberían quedar a nivel de la superficie exterior o sobresalir ligeramente, para evitar que su accionamiento requiera introducir el dedo en la carcasa.

**Sustitución de la protoboard:** el uso de una placa de circuito impreso o una placa perforada eliminaría gran parte de los conductores puente, reduciendo el volumen ocupado y el riesgo de conexiones intermitentes.

**Conectores modulares para los transductores:** la incorporación de conectores desmontables y extensiones de longitud definida permitiría ajustar la posición de los transductores sin modificar el cableado interno.

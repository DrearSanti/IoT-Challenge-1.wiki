<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Challenge #1 – Sistema IoT de Monitoreo y Alerta Temprana por Escasez Hídrica</h1>
<h2>Introducción</h2>
<p>En este challenge se diseñó, desarrolló e implementó un prototipo funcional de un sistema IoT de bajo costo para el monitoreo de disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de la región Sabana Centro, en el departamento de Cundinamarca.</p>
<p>El sistema integra la medición continua de una variable hidráulica, el nivel de almacenamiento, con variables meteorológicas asociadas a la evaporación potencial: temperatura, humedad relativa, presión atmosférica y radiación solar. Estas señales heterogéneas se combinan mediante una lógica de fusión que produce un índice de riesgo compuesto, a partir del cual el sistema determina un estado de alerta escalonado en tres niveles.</p>
<p>Adicionalmente, el prototipo calcula el Déficit de Presión de Vapor a partir de la ecuación de Tetens, magnitud física que cuantifica la demanda evaporativa de la atmósfera y que constituye el término aerodinámico del método estándar de la FAO para estimar evapotranspiración de referencia.</p>
<p>Se abordaron conceptos fundamentales de sistemas embebidos como la comunicación por bus I2C, el muestreo no bloqueante mediante temporizadores independientes, la persistencia de datos en memoria no volátil y la gestión explícita de memoria en arquitecturas de recursos limitados.</p>
<p>La notificación al usuario ocurre íntegramente in situ, sin depender de ninguna red de comunicaciones, atendiendo la restricción operativa establecida en el enunciado del reto y respondiendo al contexto real de las zonas rurales de la región, donde la cobertura de telecomunicaciones es desigual.</p>
<h2>Objetivos</h2>
<h3>Objetivo General</h3>
<p>Diseñar, implementar y validar un prototipo funcional de sistema IoT de bajo costo capaz de monitorear en tiempo real la disponibilidad de agua y las condiciones meteorológicas asociadas a la evaporación potencial, y de emitir alertas tempranas de forma autónoma sin uso de redes de comunicación convencionales.</p>
<h3>Objetivos Específicos</h3>
<ul>
<li>Seleccionar e integrar un conjunto de sensores capaz de medir nivel de agua y variables meteorológicas críticas sobre un microcontrolador de recursos limitados.</li>
<li>Implementar una lógica de fusión multivariable que combine señales expresadas en unidades heterogéneas en un índice de riesgo único e interpretable.</li>
<li>Incorporar el Déficit de Presión de Vapor como fundamento físico de la estimación de demanda evaporativa, en lugar de evaluar temperatura y humedad de forma aislada.</li>
<li>Fundamentar la ponderación de las variables con base en la metodología del Sistema de Indicadores Hídricos del IDEAM.</li>
<li>Diseñar un sistema de notificación in situ con redundancia de canales visual y sonoro.</li>
<li>Implementar persistencia de datos históricos que permita distinguir un evento puntual de un régimen sostenido de sequía.</li>
<li>Desarrollar una interfaz de usuario local navegable con recursos de entrada mínimos.</li>
<li>Validar experimentalmente el funcionamiento del prototipo mediante un protocolo de integración incremental.</li>
</ul>
<h2>Arquitectura del Sistema</h2>
<p>El prototipo se organiza en cuatro capas funcionales. Las tres primeras describen el flujo principal de información, desde la adquisición física hasta la notificación al usuario, mientras que la cuarta permite al operador consultar el estado del sistema sin interrumpir ese flujo.</p>
<pre><code class="language-mermaid">flowchart TD
    subgraph SENSADO["CAPA DE SENSADO"]
        BME["BME280&lt;br/&gt;Temperatura · Humedad · Presión&lt;br/&gt;Bus I2C"]
        AJ["AJ-SR04M&lt;br/&gt;Nivel de agua&lt;br/&gt;Trigger / Echo"]
        TCS["TCS230&lt;br/&gt;Radiación solar&lt;br/&gt;Frecuencia de pulsos"]
    end

    subgraph PROCESAMIENTO["CAPA DE PROCESAMIENTO"]
        MCU["Arduino UNO R3 — ATmega328P&lt;br/&gt;Adquisición no bloqueante&lt;br/&gt;Índice de riesgo por deltas&lt;br/&gt;Cálculo de VPD&lt;br/&gt;Evaluación de sequía por periodo"]
        EEPROM[("EEPROM interna&lt;br/&gt;Histórico de 4 periodos")]
    end

    subgraph NOTIFICACION["CAPA DE NOTIFICACIÓN"]
        LCD["LCD 16x2 I2C&lt;br/&gt;Variables · Menú · VPD"]
        LEDS["LEDs semáforo&lt;br/&gt;Verde · Amarillo · Rojo"]
        BUZZ["Buzzer&lt;br/&gt;En paralelo con LED rojo"]
    end

    subgraph INTERACCION["CAPA DE INTERACCIÓN"]
        BTN["Pulsadores&lt;br/&gt;Navegación jerárquica de menú"]
    end

    BME --&gt;|A4 / A5| MCU
    AJ --&gt;|D2 / D3| MCU
    TCS --&gt;|D4 / D5 / D6 / D13| MCU

    MCU &lt;--&gt; EEPROM

    MCU --&gt;|A4 / A5| LCD
    MCU --&gt;|D7 / D8 / D9| LEDS
    LEDS -.-&gt;|D9| BUZZ

    BTN --&gt;|D11 / D12| MCU
</code></pre>
<h3>Flujo de información</h3>
<p>La <strong>capa de sensado</strong> adquiere cuatro variables físicas mediante tres sensores con interfaces heterogéneas: bus I2C para las variables meteorológicas, disparo y eco para el nivel de agua, y medición de ancho de pulso para la radiación solar. Cada sensor se muestrea a una frecuencia acorde con la dinámica de la variable que mide.</p>
<p>La <strong>capa de procesamiento</strong> ejecuta la adquisición mediante temporizadores independientes, evalúa dos índices de riesgo sobre escalas temporales distintas, calcula el Déficit de Presión de Vapor y persiste los promedios por periodo en memoria no volátil, de modo que el histórico sobreviva a cortes de energía.</p>
<p>La <strong>capa de notificación</strong> traduce el resultado de la evaluación en señales perceptibles por tres vías: valores numéricos en pantalla, codificación por color del estado de riesgo, y alarma sonora. El buzzer se conecta en paralelo con el LED rojo, de forma que el canal sonoro se reserva exclusivamente para la condición crítica. Esta decisión evita la fatiga de alarma que produciría una señal sonora en cada nivel de alerta.</p>
<p>La <strong>capa de interacción</strong> permite navegar una estructura jerárquica de menús mediante dos pulsadores, empleando discriminación entre pulsación breve y sostenida para obtener funcionalidad completa con recursos de entrada mínimos.</p>
<h3>Asignación de recursos del microcontrolador</h3>

Pin | Asignación
-- | --
A4, A5 | Bus I2C compartido: BME280 y pantalla LCD
D2, D3 | Sensor ultrasónico AJ-SR04M (trigger y echo)
D4, D5, D6 | Sensor de luz TCS230 (selección de filtro y salida)
D13 | Sensor de luz TCS230 (escalado de frecuencia)
D7, D8 | LEDs verde y amarillo
D9 | LED rojo y buzzer en paralelo
D11, D12 | Pulsadores de navegación
D0, D1 | Reservados para comunicación serial
A0 a A3 | Disponibles para expansión


<p>La señalización intermitente asociada al Déficit de Presión de Vapor tiene precedencia sobre la señalización estable del índice por deltas, de modo que una condición de demanda evaporativa severa resulta perceptible incluso cuando el nivel de agua aún no ha descendido.</p>
<h2>Navegación de la Wiki</h2>
<ul>
<li>[[02-Contexto y Justificación]]</li>
<li>[[03-Restricciones de Diseño]]</li>
<li>[[04-Arquitectura del sistema]]</li>
<li>[[05-Diseño de Hardware]]</li>
<li>[[06-Diseño de Software]]</li>
<li>[[07-Lógica de Fusión y Alertas]]</li>
<li>[[08-Pruebas y Resultados]]</li>
<li>[[09-Problemas y Soluciones]]</li>
<li>[[10-Autoevaluación]]</li>
<li>[[11-Modelo de Negocio]]</li>
<li>[[12-Uso de IA]]</li>
<li>[[13-Conclusiones y Trabajo Futuro]]</li>
<li>[[14-Anexos y Referencias]]</li>
</ul>
<h2>Equipo de Trabajo</h2>
<ul>
<li>Esteban Sequeda</li>
<li>Santiago Pulido</li>
<li>Santiago Escobar</li>
</ul>
<p>El detalle de roles, actividades y contribuciones individuales de cada integrante se encuentra documentado en la sección de Anexos.</p>
<h2>Video Demostrativo</h2>
<p>[Enlace al video demostrativo de la etapa de validación del prototipo funcional]</p>
<h2>Nota</h2>
<p>Este challenge fue desarrollado como parte de la asignatura Internet de las Cosas (2026-2) de la Facultad de Ingeniería de la Universidad de La Sabana, cumpliendo con los requerimientos establecidos en el enunciado del reto.</p></body></html><!--EndFragment-->
</body>
</html>
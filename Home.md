# Challenge #1 – Sistema IoT de Monitoreo y Alerta Temprana por Escasez Hídrica

## Introducción

En este challenge se diseñó, desarrolló e implementó un prototipo funcional de un sistema IoT de bajo costo para el monitoreo de disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de la región Sabana Centro, en el departamento de Cundinamarca.

El sistema integra la medición continua de una variable hidráulica, el nivel de almacenamiento, con variables meteorológicas asociadas a la evaporación potencial: temperatura, humedad relativa, presión atmosférica y radiación solar. Estas señales heterogéneas se combinan mediante una lógica de fusión que produce un índice de riesgo compuesto, a partir del cual el sistema determina un estado de alerta escalonado en tres niveles.

Adicionalmente, el prototipo calcula el Déficit de Presión de Vapor a partir de la ecuación de Tetens, magnitud física que cuantifica la demanda evaporativa de la atmósfera y que constituye el término aerodinámico del método estándar de la FAO para estimar evapotranspiración de referencia.

Se abordaron conceptos fundamentales de sistemas embebidos como la comunicación por bus I2C, el muestreo no bloqueante mediante temporizadores independientes, la persistencia de datos en memoria no volátil y la gestión explícita de memoria en arquitecturas de recursos limitados.

La notificación al usuario ocurre íntegramente in situ, sin depender de ninguna red de comunicaciones, atendiendo la restricción operativa establecida en el enunciado del reto y respondiendo al contexto real de las zonas rurales de la región, donde la cobertura de telecomunicaciones es desigual.

## Objetivos

### Objetivo General

Diseñar, implementar y validar un prototipo funcional de sistema IoT de bajo costo capaz de monitorear en tiempo real la disponibilidad de agua y las condiciones meteorológicas asociadas a la evaporación potencial, y de emitir alertas tempranas de forma autónoma sin uso de redes de comunicación convencionales.

### Objetivos Específicos

- Seleccionar e integrar un conjunto de sensores capaz de medir nivel de agua y variables meteorológicas críticas sobre un microcontrolador de recursos limitados.
- Implementar una lógica de fusión multivariable que combine señales expresadas en unidades heterogéneas en un índice de riesgo único e interpretable.
- Incorporar el Déficit de Presión de Vapor como fundamento físico de la estimación de demanda evaporativa, en lugar de evaluar temperatura y humedad de forma aislada.
- Fundamentar la ponderación de las variables con base en la metodología del Sistema de Indicadores Hídricos del IDEAM.
- Diseñar un sistema de notificación in situ con redundancia de canales visual y sonoro.
- Implementar persistencia de datos históricos que permita distinguir un evento puntual de un régimen sostenido de sequía.
- Desarrollar una interfaz de usuario local navegable con recursos de entrada mínimos.
- Validar experimentalmente el funcionamiento del prototipo mediante un protocolo de integración incremental.

## Arquitectura del Sistema

El prototipo se organiza en cuatro capas funcionales. Las tres primeras describen el flujo principal de información, desde la adquisición física hasta la notificación al usuario, mientras que la cuarta permite al operador consultar el estado del sistema sin interrumpir ese flujo.

```mermaid
flowchart TD
    subgraph SENSADO["CAPA DE SENSADO"]
        BME["BME280<br/>Temperatura · Humedad · Presión<br/>Bus I2C"]
        AJ["AJ-SR04M<br/>Nivel de agua<br/>Trigger / Echo"]
        TCS["TCS230<br/>Radiación solar<br/>Frecuencia de pulsos"]
    end

    subgraph PROCESAMIENTO["CAPA DE PROCESAMIENTO"]
        MCU["Arduino UNO R3 — ATmega328P<br/>Adquisición no bloqueante<br/>Índice de riesgo por deltas<br/>Cálculo de VPD<br/>Evaluación de sequía por periodo"]
        EEPROM[("EEPROM interna<br/>Histórico de 4 periodos")]
    end

    subgraph NOTIFICACION["CAPA DE NOTIFICACIÓN"]
        LCD["LCD 16x2 I2C<br/>Variables · Menú · VPD"]
        LEDS["LEDs semáforo<br/>Verde · Amarillo · Rojo"]
        BUZZ["Buzzer<br/>En paralelo con LED rojo"]
    end

    subgraph INTERACCION["CAPA DE INTERACCIÓN"]
        BTN["Pulsadores<br/>Navegación jerárquica de menú"]
    end

    BME -->|A4 / A5| MCU
    AJ -->|D2 / D3| MCU
    TCS -->|D4 / D5 / D6 / D13| MCU

    MCU <--> EEPROM

    MCU -->|A4 / A5| LCD
    MCU -->|D7 / D8 / D9| LEDS
    LEDS -.->|D9| BUZZ

    BTN -->|D11 / D12| MCU
```

### Flujo de información

La **capa de sensado** adquiere cuatro variables físicas mediante tres sensores con interfaces heterogéneas: bus I2C para las variables meteorológicas, disparo y eco para el nivel de agua, y medición de ancho de pulso para la radiación solar. Cada sensor se muestrea a una frecuencia acorde con la dinámica de la variable que mide.

La **capa de procesamiento** ejecuta la adquisición mediante temporizadores independientes, evalúa dos índices de riesgo sobre escalas temporales distintas, calcula el Déficit de Presión de Vapor y persiste los promedios por periodo en memoria no volátil, de modo que el histórico sobreviva a cortes de energía.

La **capa de notificación** traduce el resultado de la evaluación en señales perceptibles por tres vías: valores numéricos en pantalla, codificación por color del estado de riesgo, y alarma sonora. El buzzer se conecta en paralelo con el LED rojo, de forma que el canal sonoro se reserva exclusivamente para la condición crítica. Esta decisión evita la fatiga de alarma que produciría una señal sonora en cada nivel de alerta.

La **capa de interacción** permite navegar una estructura jerárquica de menús mediante dos pulsadores, empleando discriminación entre pulsación breve y sostenida para obtener funcionalidad completa con recursos de entrada mínimos.

### Asignación de recursos del microcontrolador

| Pin | Asignación |
|---|---|
| A4, A5 | Bus I2C compartido: BME280 y pantalla LCD |
| D2, D3 | Sensor ultrasónico AJ-SR04M (trigger y echo) |
| D4, D5, D6 | Sensor de luz TCS230 (selección de filtro y salida) |
| D13 | Sensor de luz TCS230 (escalado de frecuencia) |
| D7, D8 | LEDs verde y amarillo |
| D9 | LED rojo y buzzer en paralelo |
| D11, D12 | Pulsadores de navegación |
| D0, D1 | Reservados para comunicación serial |
| A0 a A3 | Disponibles para expansión |

## Descripción General

El sistema está compuesto por cuatro capas principales:

- **Capa de sensado:** integra el sensor BME280 para temperatura, humedad relativa y presión atmosférica sobre bus I2C; el sensor ultrasónico AJ-SR04M para la medición del nivel de agua; y el sensor TCS230 como proxy de radiación solar, configurado en el canal sin filtro cromático.
- **Capa de procesamiento:** un microcontrolador Arduino UNO R3 ejecuta la adquisición no bloqueante, las dos evaluaciones de riesgo, el cálculo del Déficit de Presión de Vapor y la gestión de la persistencia en EEPROM.
- **Capa de notificación:** una pantalla LCD de 16x2 caracteres presenta las variables en tiempo real y el estado de evaporación, un semáforo de LEDs codifica el estado de riesgo por color, y un buzzer acoplado al indicador rojo emite la alarma sonora ante condición crítica.
- **Capa de interacción:** dos pulsadores permiten navegar un menú de seis opciones mediante discriminación entre pulsación breve y sostenida.

### Sistemas de evaluación implementados

El prototipo implementa tres evaluaciones complementarias que operan sobre escalas temporales y fundamentos distintos:

| Evaluación | Escala | Fundamento | Salida |
|---|---|---|---|
| Índice de riesgo por deltas | Tiempo real | Variación ponderada respecto a una línea base registrada por el operador | Semáforo estable |
| Déficit de Presión de Vapor | Tiempo real | Ecuación de Tetens sobre temperatura y humedad | Semáforo intermitente y pantalla dedicada |
| Índice de sequía por periodo | Promedios acumulados | Condiciones booleanas ponderadas sobre promedios históricos | Alerta de sequía de largo plazo |

La señalización intermitente asociada al Déficit de Presión de Vapor tiene precedencia sobre la señalización estable del índice por deltas, de modo que una condición de demanda evaporativa severa resulta perceptible incluso cuando el nivel de agua aún no ha descendido.

## Navegación de la Wiki

- [[02-Contexto y Justificación]]
- [[03-Restricciones de Diseño]]
- [[04-Arquitectura del sistema]]
- [[05-Diseño de Hardware]]
- [[06-Diseño de Software]]
- [[07-Lógica de Fusión y Alertas]]
- [[08-Pruebas y Resultados]]
- [[09-Problemas y Soluciones]]
- [[10-Autoevaluación]]
- [[11-Modelo de Negocio]]
- [[12-Uso de IA]]
- [[13-Conclusiones y Trabajo Futuro]]
- [[14-Anexos y Referencias]]

## Equipo de Trabajo

- Esteban Sequeda
- Santiago Pulido
- Santiago Escobar

El detalle de roles, actividades y contribuciones individuales de cada integrante se encuentra documentado en la sección de Anexos.

## Video Demostrativo

[Enlace al video demostrativo de la etapa de validación del prototipo funcional]

## Nota

Este challenge fue desarrollado como parte de la asignatura Internet de las Cosas (2026-2) de la Facultad de Ingeniería de la Universidad de La Sabana, cumpliendo con los requerimientos establecidos en el enunciado del reto.

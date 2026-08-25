# 04 - Arquitectura del Sistema

En esta sección se describe la organización estructural del prototipo: cómo se distribuyen sus componentes, cómo fluye la información entre ellos y qué criterios sustentan esa organización.

---

## 1. Visión general

El sistema se estructura en cuatro capas funcionales. Las tres primeras conforman el flujo principal de información, desde la adquisición de magnitudes físicas hasta la emisión de la alerta. La cuarta permite al operador consultar el estado sin interrumpir ese flujo.

| Capa | Función | Componentes |
|---|---|---|
| Sensado | Adquisición de magnitudes físicas del entorno | BME280, AJ-SR04M, TCS230 |
| Procesamiento | Evaluación de riesgo y persistencia de datos | Arduino UNO R3, EEPROM interna |
| Notificación | Traducción del estado a señales perceptibles | LCD 16x2, LEDs semáforo, buzzer |
| Interacción | Consulta y configuración por parte del operador | Pulsadores |

---

## 2. Arquitectura de hardware

### 2.1 Diagrama de bloques

```mermaid
flowchart TD
    subgraph SENSADO["CAPA DE SENSADO"]
        BME["BME280<br/>Temperatura · Humedad · Presión"]
        AJ["AJ-SR04M<br/>Nivel de agua"]
        TCS["TCS230<br/>Índice de luminosidad"]
    end

    subgraph PROCESAMIENTO["CAPA DE PROCESAMIENTO"]
        MCU["Arduino UNO R3<br/>ATmega328P · 16 MHz<br/>32 KB Flash · 2 KB SRAM"]
        MEM[("EEPROM 1 KB<br/>Histórico persistente")]
    end

    subgraph NOTIFICACION["CAPA DE NOTIFICACIÓN"]
        LCD["LCD 16x2<br/>Expansor PCF8574"]
        LV["LED verde"]
        LA["LED amarillo"]
        LR["LED rojo"]
        BZ["Buzzer activo"]
    end

    subgraph INTERACCION["CAPA DE INTERACCIÓN"]
        P1["Pulsador 1<br/>Navegar y seleccionar"]
        P2["Pulsador 2<br/>Retroceder"]
    end

    BME -->|I2C · A4 A5| MCU
    AJ -->|D2 TRIG · D3 ECHO| MCU
    TCS -->|D4 D5 D6 D13| MCU

    MCU <-->|Lectura y escritura| MEM

    MCU -->|I2C · A4 A5| LCD
    MCU -->|D7| LV
    MCU -->|D8| LA
    MCU -->|D9| LR
    LR -.->|Paralelo eléctrico| BZ

    P1 -->|D11| MCU
    P2 -->|D12| MCU
```

### 2.2 Criterios de la arquitectura de hardware

**Compartición del bus I2C:** El sensor meteorológico y la pantalla comparten el mismo par de líneas, distinguiéndose por dirección lógica. Esta decisión libera pines digitales que de otro modo consumiría una interfaz paralela.

**Segregación de sensores por interfaz:** Los dos sensores restantes no admiten comunicación I2C: el ultrasónico opera por disparo y eco, y el de luminosidad entrega frecuencia de pulsos. Ambos requieren rutinas de lectura específicas sobre pines digitales dedicados.

**Acoplamiento del buzzer al indicador crítico:** El buzzer se conecta en paralelo con el LED rojo en lugar de disponer de un pin propio. Esta decisión reserva el canal sonoro exclusivamente para la condición crítica y evita la fatiga de alarma que produciría una señal audible en cada nivel.

**Reserva de pines de comunicación serial:** Los dos primeros pines digitales permanecen sin uso, dado que el sistema los emplea para la traza de diagnóstico durante desarrollo y calibración.

---

## 3. Arquitectura de software

### 3.1 Diagrama de bloques

```mermaid
flowchart TD
    INIT["setup()<br/>Inicialización de periféricos<br/>Autodiagnóstico de sensores y LEDs<br/>Carga de histórico desde EEPROM"]

    LOOP{{"loop()<br/>Despacho por temporizadores"}}

    ADQ["MÓDULO DE ADQUISICIÓN<br/>Nivel cada 150 ms<br/>Meteorología cada 2000 ms<br/>Salida: variables en caché"]

    FUS["MÓDULO DE FUSIÓN EN TIEMPO REAL<br/>Deltas contra línea base<br/>Normalización y ponderación<br/>Umbral duro de emergencia"]

    VPD["MÓDULO DE DEMANDA EVAPORATIVA<br/>Ecuación de Tetens<br/>Cálculo de VPD en kPa<br/>Índice de demanda evaporativa"]

    HIST["MÓDULO DE HISTÓRICO<br/>Acumulación de promedios<br/>Cierre de periodo y escritura<br/>Conteo de periodos adversos"]

    NOT["MÓDULO DE NOTIFICACIÓN<br/>Semáforo estable o intermitente<br/>Renderizado de pantalla"]

    UI["MÓDULO DE INTERFAZ<br/>Antirrebote y discriminación temporal<br/>Máquina de estados de menú"]

    INIT --> LOOP
    LOOP --> ADQ
    ADQ --> FUS
    ADQ --> VPD
    ADQ --> HIST
    FUS --> NOT
    VPD --> NOT
    HIST --> NOT
    LOOP --> UI
    UI --> NOT
```

### 3.2 Arquitectura de muestreo no bloqueante

El sistema no emplea esperas bloqueantes en su flujo principal. Cada módulo dispone de un temporizador propio basado en el tiempo transcurrido desde el arranque, lo que permite concurrencia cooperativa sobre un microcontrolador de un solo hilo de ejecución.

| Proceso | Periodo | Justificación del periodo |
|---|---|---|
| Lectura del nivel de agua | 150 ms | Límite práctico del transductor; periodos menores generan solapamiento de ecos |
| Lectura meteorológica y de luminosidad | 2000 ms | Las variables atmosféricas cambian en escalas de minutos |
| Rotación de pantalla | 3000 ms | Tiempo de lectura cómodo para un operador humano |
| Refresco de vista individual | 500 ms | Percepción de valor en vivo sin parpadeo |
| Intermitencia de alerta evaporativa | 400 ms | Cadencia perceptible como señal de urgencia |
| Cierre de periodo histórico | Configurable | Escala del fenómeno de sequía |
| Lectura de pulsadores | Cada ciclo | Respuesta inmediata a la acción del operador |

La consecuencia funcional de esta arquitectura es directa: la detección de un descenso abrupto de nivel depende de la densidad temporal del muestreo, y una arquitectura bloqueante reduciría esa densidad en un orden de magnitud.

### 3.3 Variables en caché

Cada sensor actualiza variables globales a su propio ritmo. Los módulos de evaluación y de notificación leen de esas variables sin disparar mediciones por sí mismos.

Esta separación entre adquisición y consumo permite que la navegación del menú, el renderizado de pantalla y la evaluación de riesgo operen sin acoplarse a la frecuencia de ningún sensor en particular.

---

## 4. Diagramas de estados

### 4.1 Estados del sistema de alerta

```mermaid
stateDiagram-v2
    [*] --> SinCalibrar

    SinCalibrar: SIN CALIBRAR
    SinCalibrar: Los tres LEDs apagados
    SinCalibrar: No hay línea base de referencia

    Normal: NORMAL
    Normal: LED verde estable

    Alerta: ALERTA
    Alerta: LED amarillo estable

    Critico: CRÍTICO
    Critico: LED rojo estable y buzzer

    EvapAlta: DEMANDA EVAPORATIVA ALTA
    EvapAlta: LED amarillo intermitente

    EvapMuyAlta: DEMANDA EVAPORATIVA MUY ALTA
    EvapMuyAlta: LED rojo intermitente y buzzer

    SinCalibrar --> Normal : registrar línea base

    Normal --> Alerta : índice mayor o igual a 0.3
    Alerta --> Critico : índice mayor o igual a 0.6
    Alerta --> Normal : índice menor a 0.3
    Critico --> Alerta : índice menor a 0.6
    Normal --> Critico : descenso superior al umbral de emergencia

    Normal --> EvapAlta : VPD mayor o igual a 1.2 kPa
    Alerta --> EvapAlta : VPD mayor o igual a 1.2 kPa
    EvapAlta --> EvapMuyAlta : VPD mayor o igual a 1.6 kPa
    EvapMuyAlta --> EvapAlta : VPD menor a 1.6 kPa
    EvapAlta --> Normal : VPD menor a 1.2 kPa
```

Los estados asociados a la demanda evaporativa tienen precedencia sobre los estados del índice por deltas mientras la condición se mantenga. Esta jerarquía responde a que una demanda evaporativa severa constituye una condición de riesgo aunque el nivel de agua todavía no haya descendido, dado que anticipa la pérdida futura.

La señalización intermitente distingue perceptualmente ambos orígenes: el índice por deltas produce indicación estable, mientras que la demanda evaporativa produce indicación intermitente.

### 4.2 Estados de la interfaz de menú

```mermaid
stateDiagram-v2
    [*] --> Rotacion

    Rotacion: ROTACIÓN AUTOMÁTICA
    Rotacion: Cuatro pantallas cada 3 s

    MenuPrincipal: MENÚ PRINCIPAL
    MenuPrincipal: Seis opciones

    MenuVariables: SELECCIÓN DE VARIABLE
    MenuVariables: Cinco variables

    Variable: VARIABLE INDIVIDUAL
    Variable: Refresco cada 500 ms

    Historial: HISTÓRICO
    Historial: Cuatro periodos por tres subpáginas

    Evaporacion: DEMANDA EVAPORATIVA
    Evaporacion: Índice y VPD en kPa

    Simulacion: SIMULACIÓN
    Simulacion: Cuatro muestras manuales

    Confirmacion: CONFIRMACIÓN
    Confirmacion: Acuse de línea base

    Rotacion --> MenuPrincipal : pulsación breve P1
    MenuPrincipal --> MenuPrincipal : pulsación breve P1 cicla opciones

    MenuPrincipal --> MenuVariables : sostenida en opción 1
    MenuPrincipal --> Confirmacion : sostenida en opción 2
    MenuPrincipal --> Historial : sostenida en opción 3
    MenuPrincipal --> Simulacion : sostenida en opción 4
    MenuPrincipal --> Evaporacion : sostenida en opción 5
    MenuPrincipal --> Rotacion : sostenida en opción 6

    MenuVariables --> Variable : pulsación sostenida P1
    Variable --> MenuVariables : P2
    MenuVariables --> MenuPrincipal : P2
    Historial --> MenuPrincipal : P2
    Evaporacion --> MenuPrincipal : P2
    Confirmacion --> MenuPrincipal : temporizador o P2
    Simulacion --> MenuPrincipal : al finalizar
    MenuPrincipal --> Rotacion : P2
```

---

## 5. Arquitectura en el modelo de capas IoT

Un sistema IoT convencional se organiza en tres capas: percepción, red y aplicación. La restricción de operar sin redes de comunicación produce una particularidad estructural que conviene explicitar.

| Capa del modelo IoT | Implementación en este prototipo |
|---|---|
| Percepción | Los tres sensores y sus interfaces de adquisición |
| Red | Ausente por restricción del enunciado; el transporte se limita a los buses internos entre microcontrolador y periféricos |
| Aplicación | Lógica de fusión, evaluación de sequía, interfaz de usuario y notificación, todas residentes en el microcontrolador |

La ausencia de capa de red no degrada la funcionalidad del sistema, sino que la concentra. En una arquitectura IoT convencional, la capa de aplicación reside típicamente en un servidor remoto y el dispositivo actúa como nodo de captura. Aquí, dispositivo y aplicación coinciden físicamente.

Esta característica se conoce como procesamiento en el borde llevado a su expresión máxima: la totalidad de la inteligencia del sistema opera en el punto de medición, sin dependencia de infraestructura externa. La contrapartida es la imposibilidad de agregar datos entre nodos, documentada en las restricciones de escalabilidad.

---

## 6. Justificación de la arquitectura adoptada

**Concentración de la lógica en el dispositivo:** Impuesta por la restricción de comunicaciones, esta decisión resulta además coherente con el contexto de despliegue: en zonas rurales con cobertura desigual, un sistema que depende de conectividad presenta puntos ciegos precisamente donde más se necesita.

**Separación entre adquisición y evaluación:** Las variables en caché desacoplan la frecuencia de medición de la frecuencia de uso, permitiendo que cada proceso opere en la escala temporal que le corresponde.

**Evaluaciones múltiples sobre fundamentos distintos:** El sistema no reduce el riesgo a un único número. El índice por deltas es empírico y relativo a una referencia registrada por el operador; el VPD es una magnitud física con unidades y fundamento en la literatura agrometeorológica; el índice de sequía es booleano sobre promedios históricos. Cada uno responde una pregunta diferente.

**Redundancia en la notificación:** Tres canales simultáneos —numérico, visual y sonoro— reducen la probabilidad de que una alerta pase desapercibida por condiciones del entorno o posición del operador.

**Interfaz independiente del flujo de seguridad:** La navegación del menú no suspende la adquisición ni la evaluación. Un operador consultando el histórico no deja el sistema ciego ante un evento en curso.

# 06 - Diseño de Software

Esta página documenta la organización del firmware, los criterios de diseño aplicados a cada módulo y los diagramas que describen su estructura y comportamiento.

La lógica de evaluación de riesgo se documenta de forma independiente en la página de lógica de fusión y alertas.

---

## 1. Entorno y dependencias

| Elemento | Descripción |
|---|---|
| Lenguaje | C++ sobre el marco de trabajo de Arduino |
| Entorno de desarrollo | Arduino IDE |
| Plataforma objetivo | ATmega328P |

### Librerías utilizadas

| Librería | Origen | Función |
|---|---|---|
| Wire | Integrada en el entorno | Comunicación por bus I2C de hardware |
| EEPROM | Integrada en el entorno | Acceso a la memoria no volátil interna |
| LiquidCrystal_I2C | Frank de Brabander | Control de la pantalla mediante expansor de puertos |
| Adafruit BME280 Library | Adafruit | Interfaz con el sensor meteorológico |
| Adafruit Unified Sensor | Adafruit | Capa de abstracción requerida por la anterior |
| math | Biblioteca estándar | Función exponencial para el cálculo del déficit de presión de vapor |

---

## 2. Organización modular

El firmware se organiza en seis módulos funcionales. La separación es conceptual, dado que el entorno de Arduino no impone una estructura de compilación por módulos, pero se refleja en la agrupación de funciones y en la delimitación de responsabilidades.

| Módulo | Responsabilidad | Funciones principales |
|---|---|---|
| Adquisición | Lectura de los transductores y validación de rango | `medirDistancia`, `medirLuz` |
| Fusión en tiempo real | Evaluación del índice de riesgo por variación | `evaluarRiesgo` |
| Demanda evaporativa | Cálculo del déficit de presión de vapor y su índice | `calcularVPD`, `calcularProbabilidadEvaporacion`, `aproximarLux` |
| Histórico | Acumulación, persistencia y evaluación de tendencia | `acumularMuestraSemana`, `cerrarSemana`, `calcularScoreSemana`, `evaluarSequiaLargoPlazo` |
| Notificación | Traducción del estado a señales perceptibles | `actualizarLeds`, funciones de renderizado de pantalla |
| Interfaz | Lectura de entradas y navegación del menú | `leerPulsadores`, `accionPulsador1Corto`, `accionPulsador1Largo`, `accionPulsador2` |

---

## 3. Criterios de diseño

### 3.1 Arquitectura no bloqueante

**Problema que resuelve:** la versión inicial del firmware encadenaba llamadas de espera para espaciar las lecturas y la rotación de pantalla. El resultado fue que el transductor de nivel se muestreaba aproximadamente una vez cada doce segundos, y los pulsadores no respondían durante los intervalos de espera.

**Solución adoptada:** cada proceso dispone de un temporizador propio basado en el tiempo transcurrido desde el arranque. En cada vuelta del ciclo principal, cada módulo verifica si ha transcurrido su intervalo y actúa en consecuencia.

**Resultado:** la frecuencia efectiva de muestreo del transductor de nivel pasó a más de seis lecturas por segundo, manteniendo la rotación de pantalla en tres segundos.

Esta arquitectura constituye una forma de concurrencia cooperativa sobre un procesador de un solo hilo de ejecución.

### 3.2 Frecuencias de muestreo diferenciadas

Las variables no cambian a la misma velocidad, por lo que muestrearlas todas al mismo ritmo desperdicia ciclos sin ganancia informativa.

| Proceso | Intervalo | Criterio |
|---|---|---|
| Nivel de agua | 150 ms | Límite práctico del transductor para evitar solapamiento de ecos |
| Variables meteorológicas y luminosidad | 2000 ms | Dinámica natural de las variables atmosféricas |
| Rotación de pantalla | 3000 ms | Tiempo de lectura cómodo para un operador |
| Refresco de vista individual | 500 ms | Percepción de valor en vivo sin parpadeo |
| Intermitencia de alerta evaporativa | 400 ms | Cadencia perceptible como señal de urgencia |
| Lectura de pulsadores | Cada ciclo | Respuesta inmediata a la acción del operador |

El límite inferior del intervalo del transductor de nivel no está determinado por la capacidad de procesamiento sino por la física del sensor: disparos más frecuentes producen solapamiento entre el eco de un pulso y la emisión del siguiente.

### 3.3 Variables en caché

Cada transductor actualiza variables globales a su propio ritmo. Los módulos de evaluación y de notificación leen de esas variables sin disparar mediciones por sí mismos.

Esta separación permite que la navegación del menú, el renderizado de pantalla y la evaluación de riesgo operen sin acoplarse a la frecuencia de ningún transductor en particular. La pantalla nunca provoca una medición; únicamente muestra el último valor disponible.

### 3.4 Validación de entrada en frontera

Las lecturas de los transductores se validan antes de propagarse a la lógica de decisión.

El transductor de nivel devuelve un valor negativo convencional cuando no recibe eco dentro del tiempo de espera. El transductor de luminosidad descarta además los pulsos por debajo de un ancho mínimo, dado que por debajo de ese umbral la medición opera en el límite de resolución del microcontrolador y deja de ser confiable.

Cada módulo mantiene un indicador de validez que la lógica de fusión consulta antes de incorporar esa variable al cálculo. El criterio es que una lectura no confiable debe excluirse, no sustituirse por un valor plausible.

### 3.5 Gestión explícita de memoria de datos

**Problema que resuelve:** la arquitectura del microcontrolador separa la memoria de programa de la memoria de datos, y las cadenas de texto se copian por defecto a la segunda durante la inicialización. La incorporación del sistema de menús, el histórico y los mensajes de diagnóstico elevó ese consumo hasta niveles que comprometían la estabilidad.

**Solución adoptada:** las cadenas literales de la traza de diagnóstico y de la interfaz se marcan para permanecer en memoria de programa. Los arreglos de opciones de menú y nombres de variables se ubican íntegramente en memoria de programa, con funciones lectoras que transfieren cada elemento a un buffer temporal compartido únicamente en el momento de mostrarlo.

**Consecuencia de diseño:** el buffer temporal es compartido entre ambas funciones lectoras, lo que implica que el contenido de una lectura se pierde al ejecutar la siguiente. El código respeta esta restricción utilizando el valor inmediatamente después de leerlo.

### 3.6 Máquina de estados para la interfaz

La interfaz se modela como un autómata de estados explícito, con siete estados y transiciones definidas por las acciones de los pulsadores.

Esta aproximación evita la lógica condicional anidada que produciría gestionar la navegación con banderas independientes, y hace verificable que toda transición tenga un camino de retorno.

### 3.7 Discriminación temporal en las entradas

La restricción de pines limitó la interfaz a dos elementos de entrada. Para obtener funcionalidad de navegación completa, el primer pulsador distingue entre dos tipos de accionamiento según su duración.

| Accionamiento | Umbral | Acción |
|---|---|---|
| Pulsación breve | Menor a 600 ms | Avanzar entre opciones del nivel actual |
| Pulsación sostenida | Mayor o igual a 600 ms | Ejecutar la opción resaltada |

El segundo pulsador ejecuta una única acción: retroceder un nivel en la jerarquía.

La detección de la pulsación sostenida se dispara **mientras el pulsador permanece accionado**, no al soltarlo. Esto proporciona retroalimentación inmediata al operador, que percibe la selección en el momento en que se produce.

### 3.8 Antirrebote por software

Los contactos mecánicos de los pulsadores presentan rebote durante los milisegundos posteriores al cierre. Sin filtrado, un accionamiento único se interpretaría como múltiples eventos.

El filtrado se implementa mediante una ventana temporal de treinta milisegundos: un cambio de estado solo se considera válido si el nivel se mantiene estable durante ese intervalo. Esta decisión elimina la necesidad de componentes externos.

### 3.9 Excepción deliberada a la arquitectura no bloqueante

La rutina de simulación constituye la única excepción a la arquitectura no bloqueante del sistema. Durante su ejecución, el programa espera activamente el accionamiento del pulsador para tomar cada muestra.

**Justificación:** se trata de una acción iniciada explícitamente por el operador, que permanece frente al dispositivo esperando su resultado y controlando el ritmo de la captura. No es un proceso de fondo que deba coexistir con otros.

Esta excepción está documentada como tal en el código, para evitar que se interprete como una inconsistencia de diseño.

---

## 4. Diagramas UML

### 4.1 Diagrama de componentes

```mermaid
flowchart TD
    subgraph FW["FIRMWARE"]
        ADQ["Módulo de Adquisición"]
        FUS["Módulo de Fusión<br/>en tiempo real"]
        EVA["Módulo de<br/>Demanda Evaporativa"]
        HIS["Módulo de Histórico"]
        NOT["Módulo de Notificación"]
        UI["Módulo de Interfaz"]
    end

    subgraph HW["PERIFÉRICOS"]
        SENS["Transductores"]
        MEM[("EEPROM")]
        SAL["LCD · LEDs · Buzzer"]
        ENT["Pulsadores"]
    end

    SENS --> ADQ
    ADQ --> FUS
    ADQ --> EVA
    ADQ --> HIS
    HIS <--> MEM
    FUS --> NOT
    EVA --> NOT
    HIS --> NOT
    NOT --> SAL
    ENT --> UI
    UI --> NOT
    UI --> HIS
```

### 4.2 Diagrama de clases conceptual

El firmware no emplea clases, dado que se escribió con funciones y variables globales conforme a la práctica habitual en el entorno de Arduino. El siguiente diagrama representa la organización lógica que esas funciones y variables implementan.

```mermaid
classDiagram
    class Adquisicion {
        +float temperatura
        +float humedad
        +float presion
        +float distancia
        +long luz
        +bool bmeOK
        +bool ajOK
        +bool tcsOK
        +medirDistancia() float
        +medirLuz() long
    }

    class LineaBase {
        +bool hayBaseGuardada
        +float temperaturaBase
        +float humedadBase
        +float presionBase
        +float distanciaBase
        +long luzBase
        +guardarPuntoDePartida()
    }

    class FusionTiempoReal {
        +int8 estadoRiesgo
        +float scoreRiesgo
        +evaluarRiesgo()
    }

    class DemandaEvaporativa {
        +calcularVPD(temp, humedad) float
        +calcularProbabilidadEvaporacion() float
        +aproximarLux(indice) float
    }

    class Semana {
        +float nivel
        +float temperatura
        +float humedad
        +float presionMin
        +float presionMax
        +long luz
        +uint8 valida
    }

    class Historico {
        +Semana historial[4]
        +uint8 indiceSemanaActual
        +bool alertaSequiaLargoPlazo
        +acumularMuestraSemana()
        +cerrarSemana()
        +calcularScoreSemana(actual, anterior) float
        +evaluarSequiaLargoPlazo()
        +guardarSemanaEnEEPROM(i)
        +cargarHistorialDeEEPROM()
    }

    class Notificacion {
        +actualizarLeds()
        +mostrarRotacion()
        +mostrarMenuPrincipal()
        +mostrarVariableUnica()
        +mostrarEvaporacion()
        +mostrarHistorial()
    }

    class Interfaz {
        +Nivel nivel
        +uint8 opcionMenuPrincipal
        +uint8 variableSeleccionada
        +leerPulsadores()
        +accionPulsador1Corto()
        +accionPulsador1Largo()
        +accionPulsador2()
    }

    Adquisicion --> FusionTiempoReal : provee lecturas
    Adquisicion --> DemandaEvaporativa : provee lecturas
    Adquisicion --> Historico : provee lecturas
    LineaBase --> FusionTiempoReal : referencia de comparación
    Historico "1" *-- "4" Semana : contiene
    FusionTiempoReal --> Notificacion : estado de riesgo
    DemandaEvaporativa --> Notificacion : nivel de demanda
    Historico --> Notificacion : alerta de largo plazo
    Interfaz --> Notificacion : solicita renderizado
    Interfaz --> LineaBase : registra referencia
```

### 4.3 Diagrama de secuencia del ciclo de adquisición

```mermaid
sequenceDiagram
    participant L as loop()
    participant A as Adquisición
    participant S as Transductores
    participant F as Fusión
    participant E as Demanda Evaporativa
    participant N as Notificación

    L->>A: ¿transcurrieron 150 ms?
    A->>S: disparar pulso ultrasónico
    S-->>A: duración del eco
    A->>A: validar y convertir a distancia

    L->>A: ¿transcurrieron 2000 ms?
    A->>S: leer sensor meteorológico
    S-->>A: temperatura, humedad, presión
    A->>S: medir ancho de pulso de luminosidad
    S-->>A: ancho en microsegundos
    A->>A: validar y convertir a índice

    L->>F: evaluarRiesgo()
    F->>F: calcular deltas contra línea base
    F->>F: normalizar y ponderar
    F-->>N: estado de riesgo

    L->>N: actualizarLeds()
    N->>E: calcularVPD()
    E-->>N: déficit en kPa
    N->>N: decidir señalización estable o intermitente
```

### 4.4 Diagrama de estados de la interfaz

```mermaid
stateDiagram-v2
    [*] --> Rotacion

    Rotacion: ROTACIÓN
    MenuPrincipal: MENÚ PRINCIPAL
    MenuVariables: SELECCIÓN DE VARIABLE
    Variable: VARIABLE INDIVIDUAL
    Historial: HISTÓRICO
    Evaporacion: DEMANDA EVAPORATIVA
    Simulacion: SIMULACIÓN
    Confirmacion: CONFIRMACIÓN

    Rotacion --> MenuPrincipal : P1 breve o sostenida
    MenuPrincipal --> MenuPrincipal : P1 breve cicla opciones

    MenuPrincipal --> MenuVariables : P1 sostenida en opción 1
    MenuPrincipal --> Confirmacion : P1 sostenida en opción 2
    MenuPrincipal --> Historial : P1 sostenida en opción 3
    MenuPrincipal --> Simulacion : P1 sostenida en opción 4
    MenuPrincipal --> Evaporacion : P1 sostenida en opción 5
    MenuPrincipal --> Rotacion : P1 sostenida en opción 6

    MenuVariables --> MenuVariables : P1 breve cicla variables
    MenuVariables --> Variable : P1 sostenida
    Historial --> Historial : P1 breve avanza subpágina
    Evaporacion --> Evaporacion : P1 breve alterna página

    Variable --> MenuVariables : P2
    MenuVariables --> MenuPrincipal : P2
    Historial --> MenuPrincipal : P2
    Evaporacion --> MenuPrincipal : P2
    Confirmacion --> MenuPrincipal : P2 o temporizador
    Simulacion --> MenuPrincipal : al completar las muestras
    MenuPrincipal --> Rotacion : P2
```

---

## 5. Estructura de datos persistente

El histórico se almacena mediante un registro de tamaño fijo por periodo, organizado como buffer circular de cuatro posiciones en la memoria no volátil.

| Campo | Tipo | Contenido |
|---|---|---|
| `nivel` | Decimal | Promedio de distancia del periodo |
| `temperatura` | Decimal | Promedio de temperatura |
| `humedad` | Decimal | Promedio de humedad relativa |
| `presionMin` | Decimal | Presión mínima registrada |
| `presionMax` | Decimal | Presión máxima registrada |
| `luz` | Entero | Promedio del índice de luminosidad |
| `valida` | Entero corto | Indicador de casilla con datos reales |

**Criterio del campo de validez:** una memoria no volátil nunca inicializada devuelve valores de fábrica que serían interpretados como datos numéricos legítimos. El campo de validez permite distinguir una casilla vacía de una con datos reales, y el firmware normaliza cualquier valor distinto del esperado a la condición de casilla vacía.

**Criterio de la presión mínima y máxima:** a diferencia de las demás variables, la presión no se almacena como promedio sino como intervalo. Esto responde a que la condición de interés no es el valor medio sino la estabilidad, que solo puede determinarse conociendo el rango de variación del periodo.

---

## 6. Secuencia de inicialización

El arranque ejecuta una secuencia de autodiagnóstico antes de entrar en operación normal.

1. Inicialización de la comunicación serial y del bus I2C.
2. Inicialización de la pantalla y presentación del mensaje de arranque.
3. Detección del sensor meteorológico, con intento sucesivo de ambas direcciones posibles.
4. Configuración de los pines del transductor ultrasónico y lectura de prueba.
5. Configuración del transductor de luminosidad, incluida la escala de frecuencia y el canal, y lectura de prueba.
6. Configuración de los indicadores luminosos y barrido secuencial de verificación.
7. Configuración de los pulsadores.
8. Carga del histórico desde memoria no volátil y evaluación de tendencia.
9. Presentación del resumen de estado de los transductores.
10. Inicialización de los temporizadores y entrada al ciclo principal.

**Criterio del autodiagnóstico de indicadores:** el barrido secuencial de los tres indicadores permite al operador verificar su integridad antes de confiar en ellos. Un indicador en falla que no se detecte se interpretaría como ausencia de condición de riesgo.

**Criterio del resumen de estado:** la presentación del resultado de cada transductor permite identificar una falla de conexión sin recurrir al monitor serial, lo que es relevante en un despliegue donde no hay un computador disponible.

---

## 7. Consumo de recursos

| Recurso | Utilizado | Disponible | Porcentaje |
|---|---|---|---|
| Memoria de programa | [Completar] | 32256 bytes | [Completar] |
| Memoria de datos | [Completar] | 2048 bytes | [Completar] |
| Memoria no volátil | Aproximadamente 101 bytes | 1024 bytes | Aproximadamente 10 % |

El consumo de memoria no volátil corresponde a cuatro registros de periodo más el puntero del buffer circular. El margen disponible permitiría ampliar el histórico a más periodos si el resto de recursos lo permitiera.

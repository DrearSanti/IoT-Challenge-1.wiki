# 12 - Uso de Inteligencia Artificial

Esta página se incluye en cumplimiento del requisito establecido en el enunciado del Challenge #1, que exige declarar de forma explícita el uso de asistentes de inteligencia artificial durante el desarrollo del reto.

---

## 1. Herramienta consultada

| Elemento | Detalle |
|---|---|
| Asistente utilizado | Claude (Anthropic) |
| Modalidad de acceso | Interfaz web de conversación |
| Periodo de uso | [Completar: rango de fechas en que se consultó el asistente, por ejemplo "del 14 al 25 de agosto de 2026"] |
| Integrantes que lo consultaron | [Completar: nombres de quienes interactuaron con la herramienta] |

---

## 2. Enlace a las conversaciones

[Completar: pegar aquí el enlace público de la conversación compartida con el asistente. En la interfaz web se genera desde el menú de la conversación, opción de compartir. Si se realizaron varias conversaciones, incluir todos los enlaces.]

En caso de no compartirse el enlace, la sección siguiente transcribe las instrucciones y preguntas efectivamente formuladas.

---

## 3. Instrucciones y preguntas formuladas

A continuación se relacionan las consultas realizadas al asistente, agrupadas por etapa del desarrollo.

### 3.1 Etapa de conceptualización

- Solicitud de propuesta de prototipo funcional a partir del enunciado del reto y de un listado inicial de componentes disponibles.
- Consulta sobre la viabilidad de emplear un sensor TCS230 para estimar radiación solar.
- Solicitud de descripción de una maqueta física para representar el escenario de monitoreo.

### 3.2 Etapa de diseño de hardware

- Solicitud de asignación de pines para el conjunto de componentes seleccionados, con preferencia por comunicación I2C.
- Consulta sobre los puertos correspondientes a cada terminal del TCS230.
- Consulta sobre la conexión de pulsadores de cuatro terminales.
- Consulta sobre la compatibilidad de alimentación del BME280 a cinco voltios.
- Consulta sobre el criterio de asignación de los pines destinados a los indicadores luminosos.
- Solicitud de guía consolidada de recableado organizado.
- Solicitud de generación del esquemático de conexiones del prototipo.

### 3.3 Etapa de desarrollo de firmware

- Solicitud de código base con lectura de transductores y lógica de fusión.
- Solicitud de programa de diagnóstico del bus I2C.
- Solicitud de programas de validación aislada por componente.
- Solicitud de integración incremental de cada componente sobre el código previamente validado.
- Solicitud de modificación del sistema de menús con navegación jerárquica mediante dos pulsadores.
- Solicitud de aumento de la frecuencia de muestreo del transductor ultrasónico.
- Solicitud de aumento de la sensibilidad del transductor de luminosidad.

### 3.4 Etapa de diagnóstico de fallas

- Consulta por error de compilación por librerías ausentes.
- Consulta por error de comunicación con el puerto durante la carga del programa.
- Consulta por ausencia de detección de dispositivos en el bus I2C.
- Consulta por fallo del pulsador de retroceso.
- Consulta por pérdida de detección del sensor meteorológico tras integrar un componente adicional.
- Consulta por sobrecalentamiento del módulo ultrasónico.

### 3.5 Etapa de definición de la lógica de evaluación

- Solicitud de recomendación de método de cálculo para combinar las cuatro variables en un umbral único.
- Solicitud de fundamentación de la ponderación de variables con base en normativa del IDEAM, con petición explícita de las fuentes utilizadas.

### 3.6 Etapa de documentación

- Solicitud de estructuración del contenido de la wiki conforme a los entregables del enunciado.
- Solicitud de redacción de las secciones de la documentación técnica.

[Completar: agregar cualquier consulta adicional realizada por otros integrantes del equipo que no esté relacionada aquí.]

---

## 4. Proceso de validación de las respuestas

El equipo aplicó los siguientes mecanismos de verificación sobre la información proporcionada por el asistente.

### 4.1 Validación experimental directa

Todo el código proporcionado fue compilado y ejecutado sobre el hardware real antes de ser incorporado. Ninguna afirmación funcional se aceptó sin verificación en el montaje.

Este mecanismo detectó al menos una deficiencia: el asistente entregó una versión del sistema de menús en la que el pulsador de retroceso modificaba el estado interno pero no forzaba el refresco de la pantalla, produciendo la apariencia de que el control no respondía. El equipo reportó el síntoma observado y la causa fue identificada y corregida.

### 4.2 Contraste contra hojas de datos de los componentes

Las afirmaciones sobre comportamiento de los transductores fueron contrastadas contra la documentación oficial del fabricante.

Específicamente se verificó la configuración de escala de frecuencia del TCS230 mediante sus terminales de selección, la selección de canal cromático, y las tensiones de operación admisibles del sensor meteorológico.

### 4.3 Verificación de fuentes citadas

Cuando el asistente fundamentó recomendaciones en normativa nacional, el equipo solicitó explícitamente los enlaces de origen y verificó su existencia y contenido. Las fuentes del IDEAM relacionadas en la página de referencias fueron consultadas directamente.

En este punto el asistente declaró de forma explícita una limitación relevante: el IDEAM no publica una ponderación oficial aplicable a las variables que el prototipo mide, dado que sus indicadores operan sobre precipitación, evapotranspiración y caudal.

El equipo verificó esta afirmación consultando las fuentes citadas y confirmó que la ponderación adoptada constituye un criterio de diseño propio fundamentado por analogía metodológica, no una aplicación normativa directa. Esta distinción se documenta explícitamente en la página de lógica de fusión.

### 4.4 Validación por reproducción del diagnóstico

Las hipótesis de diagnóstico propuestas por el asistente ante fallas fueron verificadas experimentalmente antes de aceptarse.

En el caso de la ausencia de detección de dispositivos en el bus I2C, el asistente propuso sucesivamente varias causas posibles. El equipo las descartó una a una mediante prueba directa hasta identificar la causa real, que resultó ser el uso de una implementación de I2C por software sobre pines distintos a los del bus de hardware.

### 4.5 Verificación cruzada de consumo de recursos

Las afirmaciones sobre optimización de memoria fueron verificadas mediante el reporte de compilación del entorno de desarrollo, comparando el consumo antes y después de aplicar las modificaciones sugeridas.

### 4.6 Corrección de terminología por parte del equipo

El equipo identificó y corrigió una imprecisión terminológica en la denominación del indicador derivado del déficit de presión de vapor. El término inicialmente empleado sugería una probabilidad estadística, cuando el valor corresponde a un índice de demanda evaporativa. La corrección se aplicó en la documentación.

[Completar: agregar cualquier otro caso en que el equipo haya corregido, descartado o modificado una propuesta del asistente.]

---

## 5. Aplicación específica a la solución alcanzada

| Aporte del asistente | Aplicación en la solución | Validación aplicada |
|---|---|---|
| Estructura de la lógica de fusión por normalización y ponderación | Implementada en la función de evaluación de riesgo | Verificación de comportamiento ante estimulación controlada de cada variable |
| Arquitectura de muestreo no bloqueante | Implementada en el ciclo principal | Medición de la frecuencia efectiva de muestreo por traza de diagnóstico |
| Configuración de escala de frecuencia del transductor de luminosidad | Reconfiguración física del terminal de selección | Comparación de respuesta diferencial antes y después del cambio |
| Identificación de la zona ciega del transductor ultrasónico | Validación de rango en firmware y ajuste de la altura de montaje | Comprobación experimental de lecturas a distancias cortas |
| Uso de directivas de memoria de programa | Aplicadas sobre cadenas literales y arreglos de menú | Contraste del reporte de compilación |
| Estructura metodológica del Índice de Vulnerabilidad al Desabastecimiento Hídrico | Fundamentación de la ponderación de variables | Consulta directa de las fuentes oficiales citadas |
| Diagnóstico de fallas de compilación y de comunicación | Resolución de dependencias y de configuración del entorno | Compilación y carga exitosas |
| Generación del esquemático de conexiones | Incorporado a la documentación de hardware | Contraste con el cableado físico del prototipo |

---

## 6. Declaración de autoría

El equipo declara que la comprensión conceptual, las decisiones de diseño, la construcción física del prototipo, la ejecución del protocolo de pruebas y la validación de los resultados son de su autoría.

El asistente de inteligencia artificial fue utilizado como herramienta de consulta técnica y de aceleración en la escritura de código y documentación, bajo verificación experimental sistemática de cada aporte incorporado.

Las decisiones que definen el carácter de la solución fueron tomadas por el equipo, entre ellas:

- La selección de las variables a medir y de los transductores empleados.
- La asignación de pesos a cada variable en el índice de riesgo.
- La definición de los niveles de alerta y sus criterios de transición.
- La decisión de acoplar la alarma sonora al indicador crítico.
- El diseño de la interfaz de usuario y su estructura de navegación.
- La incorporación del déficit de presión de vapor como fundamento físico.
- La construcción física del prototipo y la disposición de sus componentes.
- La ejecución de las pruebas y la interpretación de sus resultados.

# 10 - Autoevaluación del Protocolo de Pruebas

Esta página evalúa críticamente el protocolo de pruebas ejecutado durante el desarrollo, identificando tanto sus aciertos como sus deficiencias.

El propósito es documentar con honestidad el alcance real de la validación. Una autoevaluación que solo registrara resultados favorables no cumpliría su función.

---

## 1. Fortalezas del protocolo ejecutado

### 1.1 Integración incremental con validación por etapa

Cada componente se incorporó al montaje y se validó de forma aislada antes de continuar con el siguiente, manteniendo en todo momento un sistema en estado funcional conocido.

Esta decisión demostró su valor de forma concreta: en al menos dos ocasiones un componente previamente funcional dejó de responder tras la incorporación de uno nuevo. Dado que el sistema se encontraba en un estado verificado inmediatamente antes de cada incorporación, el diagnóstico quedó acotado a las conexiones manipuladas en ese paso.

Un protocolo de integración simultánea habría hecho considerablemente más costoso el diagnóstico de esas mismas fallas.

### 1.2 Programas de diagnóstico independientes del firmware principal

El desarrollo de programas de prueba específicos por subsistema permitió separar fallas de hardware de fallas de lógica de aplicación.

El escáner del bus I2C resultó determinante en particular: permitió confirmar la presencia física de dispositivos en el bus con independencia de si el firmware principal lograba comunicarse con ellos.

### 1.3 Instrumentación permanente mediante traza de diagnóstico

La inclusión de salida por puerto serial en todas las versiones del firmware proporcionó observabilidad continua del estado interno.

Esta instrumentación permitió detectar situaciones donde un componente funcionaba correctamente pero su efecto no era visible en la interfaz, evitando diagnósticos erróneos.

### 1.4 Validación de coexistencia y no solo de funcionamiento aislado

El protocolo incluyó una prueba específica de operación conjunta de los dos dispositivos del bus compartido, en lugar de asumir que dos componentes individualmente funcionales coexistirían sin conflicto.

Esta prueba validó explícitamente una decisión de arquitectura, no únicamente el comportamiento de las partes.

### 1.5 Autodiagnóstico incorporado al producto

El firmware ejecuta una secuencia de verificación en cada arranque: detección de cada transductor, barrido de los indicadores luminosos y presentación del resultado en pantalla.

Esta característica traslada al usuario final la capacidad de diagnóstico básico, sin requerir un computador ni conocimientos técnicos.

---

## 2. Deficiencias identificadas

### 2.1 Ausencia de verificación eléctrica preventiva

Las verificaciones con instrumento de medida se realizaron de forma reactiva, ante la aparición de síntomas, y no como paso previo a energizar un montaje modificado.

Esta deficiencia tuvo consecuencia material: se registró un episodio de sobrecalentamiento del módulo ultrasónico compatible con condición de cortocircuito. Un protocolo que incluyera verificación de continuidad entre líneas de alimentación antes de cada energización habría detectado la condición sin someter el componente a estrés eléctrico.

**Corrección propuesta:** incorporar como paso obligatorio la verificación de ausencia de continuidad entre los rieles de alimentación y referencia, con el microcontrolador desconectado, antes de energizar cualquier montaje modificado.

### 2.2 Ausencia de contraste contra instrumento de referencia

Las lecturas de los transductores se validaron por plausibilidad y por respuesta coherente ante estimulación, no por comparación contra instrumentos calibrados.

Esta deficiencia implica que el protocolo verifica que los transductores responden, pero no que sus valores sean correctos en términos absolutos. Un error sistemático de desplazamiento habría pasado inadvertido.

**Corrección propuesta:** contrastar las lecturas de temperatura y humedad contra un termohigrómetro comercial, las de distancia contra medición con instrumento métrico en varios puntos del rango operativo, y las de luminosidad contra un luxómetro.

### 2.3 Estimulación artificial no representativa de la fenomenología objetivo

El protocolo estimuló cada variable mediante métodos que producen variaciones de magnitud y velocidad distintas a las del fenómeno real.

Aproximar una fuente de calor al sensor genera un gradiente térmico abrupto y localizado; el calentamiento asociado a un evento de sequía es gradual y homogéneo. De igual forma, la variación de la entrada de luminosidad se generó mediante una fuente controlada y no mediante radiación solar.

Esto significa que la validación confirma que la lógica responde a variaciones, pero no que responda apropiadamente a las variaciones características del fenómeno que pretende detectar.

**Corrección propuesta:** ejecutar un registro continuo en condiciones no controladas durante un periodo extendido, sin actuación sobre las alertas, para caracterizar la variabilidad natural del sitio antes de fijar umbrales definitivos.

### 2.4 Ausencia de pruebas de estabilidad de larga duración

El sistema no fue sometido a operación continua durante periodos extensos. Las pruebas se ejecutaron en sesiones de duración limitada.

Esta deficiencia deja sin verificar modos de falla que solo se manifiestan con el tiempo: desbordamiento del contador temporal interno, degradación por escrituras repetidas en memoria no volátil, deriva térmica de los transductores o agotamiento progresivo de memoria.

**Corrección propuesta:** ejecutar una prueba de operación continua de al menos setenta y dos horas con registro de traza, verificando estabilidad de lecturas y ausencia de reinicios espontáneos.

### 2.5 Ausencia de pruebas de casos límite

El protocolo validó el comportamiento del sistema bajo operación nominal. No se probaron sistemáticamente las condiciones de frontera ni los escenarios de falla de componente.

Casos no cubiertos: comportamiento ante desconexión de un transductor durante la operación, comportamiento con el recipiente completamente vacío o completamente lleno, respuesta ante valores exactamente iguales a un umbral, y comportamiento del sistema si se registra la línea base bajo condiciones ya anómalas.

**Corrección propuesta:** definir una matriz de casos límite y ejecutarla de forma explícita, documentando el comportamiento observado frente al esperado.

### 2.6 Ausencia de criterios de aceptación definidos previamente

Las pruebas se evaluaron mediante juicio cualitativo sobre si el comportamiento observado resultaba razonable, sin criterios cuantitativos establecidos con anterioridad a su ejecución.

Esta deficiencia introduce riesgo de sesgo de confirmación: sin un criterio previo, la tendencia natural es interpretar el resultado obtenido como aceptable.

**Corrección propuesta:** definir para cada prueba, antes de ejecutarla, el criterio numérico de aceptación y el rango de tolerancia admisible.

### 2.7 Validación de la lógica de largo plazo mediante compresión temporal

La lógica de tendencia multiperiodo se validó reduciendo artificialmente la duración del periodo de acumulación.

Esta aproximación verifica que el algoritmo ejecuta correctamente su secuencia de operaciones, pero no valida su comportamiento bajo la variabilidad estadística real de series temporales extensas.

**Corrección propuesta:** alimentar el algoritmo con series de datos históricos reales de la región, obtenidos de fuentes públicas, para verificar si la lógica de detección habría identificado correctamente eventos pasados documentados.

### 2.8 Diagnósticos erróneos por limitaciones de accesibilidad física

Durante la depuración se atribuyó en varias ocasiones a un componente dañado lo que en realidad era una conexión incorrecta. La causa fue la dificultad de inspeccionar las conexiones dentro del espacio reducido de la carcasa.

Esta deficiencia no es del protocolo lógico sino de las condiciones físicas en que se ejecutó, pero afectó igualmente la calidad del diagnóstico.

**Corrección propuesta:** incorporar etiquetado de conductores en ambos extremos y garantizar accesibilidad a los puntos de conexión desde el diseño de la disposición física.

---

## 3. Evaluación global

| Dimensión | Valoración | Observación |
|---|---|---|
| Cobertura funcional | Adecuada | Todos los módulos fueron ejercitados |
| Cobertura de casos límite | Insuficiente | Solo se probó operación nominal |
| Rigor metrológico | Insuficiente | Sin contraste contra instrumento de referencia |
| Trazabilidad de resultados | Adecuada | Traza de diagnóstico disponible en todas las etapas |
| Representatividad de la estimulación | Limitada | Métodos artificiales no equivalentes al fenómeno real |
| Estabilidad temporal | No verificada | Sin pruebas de larga duración |
| Definición previa de criterios | Ausente | Evaluación cualitativa posterior |
| Condiciones físicas de depuración | Deficientes | Accesibilidad limitada a las conexiones |

---

## 4. Conclusión de la autoevaluación

El protocolo ejecutado es suficiente para sustentar que **el prototipo funciona**: todos los subsistemas operan, se integran correctamente y las tres evaluaciones de riesgo producen las transiciones de estado esperadas ante estimulación controlada.

El protocolo no es suficiente para sustentar que **el prototipo mide correctamente** ni que **detectaría un evento real de sequía**. Esa segunda afirmación requiere calibración metrológica, caracterización de la variabilidad natural del sitio y validación contra fenomenología documentada, ninguna de las cuales fue posible dentro del plazo del reto.

Esta distinción se considera el resultado más importante de la autoevaluación. Define además la línea de trabajo prioritaria para cualquier continuación del proyecto: sin calibración contra referencia, el sistema puede señalizar cambios pero no puede afirmar magnitudes.

<html>
<body>
<!--StartFragment--><html><head></head><body><h1>09 - Problemas y Soluciones</h1>
<p>Esta página documenta los problemas reales enfrentados durante el desarrollo del prototipo, el diagnóstico aplicado a cada uno y la solución adoptada. Se incluyen tanto fallas técnicas como dificultades constructivas y logísticas, dado que todas afectaron el resultado y el cronograma.</p>
<hr>
<h2>1. Problemas de comunicación e integración</h2>
<h3>1.1 Confusión entre bus I2C por hardware y por software</h3>
<p><strong>Síntoma.</strong> La pantalla LCD funcionaba correctamente con un programa de prueba, pero el escáner de dispositivos I2C no detectaba ningún dispositivo en el bus. Ambas observaciones parecían contradictorias.</p>
<p><strong>Diagnóstico.</strong> El programa que funcionaba empleaba una librería de I2C implementado por software, que emula el protocolo sobre pines digitales arbitrarios. El escáner, en cambio, operaba sobre el bus de hardware ubicado en los pines A4 y A5. Ambos programas se comunicaban por vías físicamente distintas, de modo que ninguna de las dos observaciones era errónea.</p>
<p><strong>Solución.</strong> Reubicación del cableado de la pantalla a los pines del bus de hardware y migración a la librería estándar. Esto liberó dos pines digitales y unificó la comunicación bajo una sola implementación.</p>
<p><strong>Aprendizaje.</strong> Ante resultados aparentemente contradictorios, conviene verificar que ambas observaciones se refieran al mismo objeto físico antes de asumir que una de ellas es incorrecta.</p>
<h3>1.2 Dependencias de compilación ausentes</h3>
<p><strong>Síntoma.</strong> La compilación falló sucesivamente por tres librerías no instaladas, revelándolas de una en una en compilaciones consecutivas.</p>
<p><strong>Diagnóstico.</strong> El compilador detiene el procesamiento en la primera directiva de inclusión no resuelta, por lo que cada intento revelaba únicamente la siguiente dependencia faltante.</p>
<p><strong>Solución.</strong> Instalación en bloque de las librerías requeridas: la del sensor meteorológico, su capa de abstracción asociada y la de control de pantalla por expansor de puertos.</p>
<p><strong>Aprendizaje.</strong> Ante un error de dependencia, conviene inventariar todas las inclusiones del programa y resolverlas simultáneamente en lugar de iterar compilaciones fallidas.</p>
<h3>1.3 Fallas de comunicación durante la carga del programa</h3>
<p><strong>Síntoma.</strong> El entorno de desarrollo reportaba imposibilidad de abrir el puerto o ausencia de respuesta del programador, con el código compilando correctamente.</p>
<p><strong>Diagnóstico.</strong> Estas fallas son independientes del programa. Las causas evaluadas fueron puerto mal seleccionado, puerto ocupado por el monitor serial, controlador del conversor USB no instalado y cable sin líneas de datos.</p>
<p><strong>Solución.</strong> Verificación sistemática de cada causa. El número de puerto asignado por el sistema operativo resultó variable entre sesiones, lo que requería reconfirmarlo antes de cada carga.</p>
<p><strong>Aprendizaje.</strong> Un programa puede compilar correctamente y aun así no llegar al microcontrolador. Reconocer esa independencia evita depurar código que no tiene el problema.</p>
<hr>
<h2>2. Problemas de sensado</h2>
<h3>2.1 Configuración de escala de frecuencia del sensor de luminosidad</h3>
<p><strong>Síntoma.</strong> El sensor TCS230 entregaba valores prácticamente constantes aunque la iluminación cambiara notoriamente. Se obtenían lecturas repetitivas cercanas a 142857 unidades.</p>
<p><strong>Diagnóstico.</strong> La configuración inicial establecía una escala de frecuencia demasiado alta, produciendo pulsos extremadamente cortos. La función de medición de ancho de pulso del Arduino no alcanzaba a resolverlos de forma confiable, y el valor repetitivo observado correspondía al límite de resolución del método, no a una lectura real.</p>
<p>El problema no era un sensor defectuoso, sino una incompatibilidad entre la velocidad de la señal generada y la capacidad de medición del microcontrolador.</p>
<p><strong>Solución.</strong> Reconfiguración de la escala de frecuencia al veinte por ciento, conectando el pin S0 a alimentación y controlando el pin S1 desde una salida digital en estado bajo. Esto alarga los pulsos y los hace medibles de forma estable.</p>
<p>Adicionalmente se incorporó un filtro que descarta pulsos por debajo de un ancho mínimo, tratándolos como lecturas no confiables en lugar de propagarlos a la lógica de decisión.</p>
<p><strong>Aprendizaje.</strong> Un valor constante en una lectura no siempre indica un sensor dañado. Puede indicar que se está midiendo en el límite de resolución del instrumento de medición, en este caso el propio microcontrolador.</p>
<h3>2.2 Zona ciega del sensor ultrasónico</h3>
<p><strong>Síntoma.</strong> El sensor AJ-SR04M devolvía lecturas nulas o erráticas cuando el objeto reflectante se encontraba próximo al transductor.</p>
<p><strong>Diagnóstico.</strong> El modelo empleado presenta una zona ciega de aproximadamente veinticinco centímetros, considerablemente mayor que la de transductores ultrasónicos más difundidos en material introductorio.</p>
<p><strong>Solución.</strong> Incorporación de validación por rango en el firmware, de modo que las lecturas dentro de la zona ciega se descarten en lugar de propagarse como valores numéricamente plausibles pero físicamente falsos. Adicionalmente, ajuste de la altura de montaje del transductor.</p>
<p><strong>Aprendizaje.</strong> Las limitaciones físicas de un componente pueden imponer restricciones sobre subsistemas aparentemente no relacionados. En este caso, una característica del sensor condicionó el diseño mecánico de la estructura de soporte.</p>
<h3>2.3 Sobrecalentamiento del módulo ultrasónico</h3>
<p><strong>Síntoma.</strong> El indicador luminoso integrado del módulo dejó de parpadear y el componente presentó calentamiento anómalo.</p>
<p><strong>Diagnóstico.</strong> Un módulo que se calienta sin carga aparente sugiere condición de cortocircuito, típicamente por inversión de las líneas de alimentación o por contacto accidental entre una línea de señal y la de alimentación en el montaje.</p>
<p><strong>Solución.</strong> Desconexión inmediata y verificación de continuidad entre las líneas de alimentación con el microcontrolador desenergizado.</p>
<p><strong>Aprendizaje.</strong> Este episodio evidenció una carencia en el protocolo de trabajo: la verificación eléctrica se realizaba de forma reactiva ante síntomas, y no de forma preventiva antes de energizar un montaje modificado. La corrección correspondiente se documenta en la página de autoevaluación.</p>
<hr>
<h2>3. Problemas de construcción física</h2>
<h3>3.1 Recableado repetido del prototipo</h3>
<p><strong>Situación.</strong> El prototipo requirió aproximadamente tres recableados completos posteriores al montaje inicial, resultando en alrededor de cuatro configuraciones de cableado distintas a lo largo del proceso.</p>
<p><strong>Causa.</strong> Cada reubicación física de un componente dentro de la carcasa obligaba a reorganizar sus conexiones. La posición de los jumpers, los puntos de conexión, la distribución de los sensores y la salida de cables hacia los elementos externos se modificaron varias veces.</p>
<p><strong>Consecuencia.</strong> Tiempo de desarrollo consumido en trabajo repetido, y aumento del riesgo de introducir errores de conexión en cada iteración.</p>
<p><strong>Aprendizaje.</strong> El diseño físico y el diseño eléctrico están acoplados. Definir la disposición física antes de cablear habría reducido sustancialmente el trabajo repetido.</p>
<h3>3.2 Deterioro de tres carcasas durante el proceso</h3>
<p><strong>Situación.</strong> Se dañaron aproximadamente tres cajas de luz plásticas durante el desarrollo.</p>
<p><strong>Causa.</strong> Las perforaciones realizadas para alojar sensores, pantalla, indicadores y pulsadores dejaban de coincidir cuando se modificaba la ubicación de los componentes. Una vez perforada, la carcasa no admite reubicación sin quedar inutilizable.</p>
<p><strong>Consecuencia.</strong> Desperdicio de material y costo adicional no previsto.</p>
<p><strong>Aprendizaje.</strong> Las operaciones irreversibles sobre el material deben ejecutarse únicamente cuando el diseño está definido. Una etapa previa de modelado digital habría permitido validar la disposición antes de perforar.</p>
<h3>3.3 Espacio interno reducido para las conexiones</h3>
<p><strong>Situación.</strong> El tamaño interno de la carcasa dificultó la manipulación de las conexiones durante el montaje y la depuración.</p>
<p><strong>Dificultades concretas.</strong> Identificación del pin correcto, inserción adecuada de los jumpers, verificación de que un cable estuviera en el puerto correspondiente, y manipulación de una conexión sin desplazar las adyacentes.</p>
<p><strong>Consecuencia relevante.</strong> En varias ocasiones se atribuyó a un componente dañado lo que en realidad era una conexión incorrecta. Esta confusión desvió el diagnóstico y consumió tiempo.</p>
<p><strong>Aprendizaje.</strong> La accesibilidad física de las conexiones no es un asunto estético sino una condición para el diagnóstico correcto. Un montaje difícil de inspeccionar produce diagnósticos erróneos.</p>
<h3>3.4 Ubicación de los pulsadores</h3>
<p><strong>Situación.</strong> Los pulsadores quedaron demasiado retraídos respecto a la superficie exterior de la carcasa, de modo que su accionamiento requiere introducir parcialmente el dedo.</p>
<p><strong>Consecuencia.</strong> Afecta la comodidad del usuario, la rapidez de navegación por el menú y la presentación del prototipo durante una demostración.</p>
<p><strong>Solución propuesta.</strong> En una versión posterior, los pulsadores deberían quedar a nivel de la superficie exterior o sobresalir ligeramente. Alternativas evaluadas incluyen pulsadores de panel, pulsadores con tapa, interruptores con protección ambiental o un elemento de navegación tipo joystick.</p>
<p><strong>Aprendizaje.</strong> La interfaz física de usuario merece el mismo nivel de diseño que la interfaz lógica. Un menú bien estructurado pierde valor si el acceso físico a sus controles es incómodo.</p>
<hr>
<h2>4. Problemas de recursos del microcontrolador</h2>
<h3>4.1 Agotamiento de memoria de datos</h3>
<p><strong>Síntoma.</strong> El entorno de compilación emitió advertencia de memoria disponible insuficiente, con riesgo de inestabilidad en tiempo de ejecución.</p>
<p><strong>Diagnóstico.</strong> La arquitectura del microcontrolador empleado separa la memoria de programa de la memoria de datos. Las cadenas de texto se copian por defecto a la memoria de datos durante la inicialización, consumiendo el recurso más escaso. La incorporación del sistema de menús, el histórico y los mensajes de diagnóstico elevó ese consumo hasta niveles críticos.</p>
<p><strong>Solución.</strong> Aplicación de la directiva correspondiente sobre las cadenas literales de la traza serial y de la interfaz, y reubicación de los arreglos de opciones de menú y nombres de variables a la memoria de programa, con funciones lectoras que las transfieren a un buffer temporal compartido únicamente en el momento de mostrarlas.</p>
<p><strong>Aprendizaje.</strong> En microcontroladores de esta clase, la interfaz de usuario basada en texto compite por memoria con la lógica de aplicación. Esa competencia debe gestionarse explícitamente desde el diseño y no descubrirse cuando el compilador advierte.</p>
<hr>
<h2>5. Problemas logísticos</h2>
<h3>5.1 Pérdida de un sensor durante el desarrollo</h3>
<p><strong>Situación.</strong> Un sensor BME280 adquirido inicialmente se extravió durante el proceso de construcción, requiriendo disponer de otra unidad para continuar las pruebas.</p>
<p><strong>Consecuencia.</strong> Pérdida de tiempo, costo adicional y retraso en el cronograma de desarrollo.</p>
<p><strong>Aprendizaje.</strong> La administración de componentes es parte del proceso de prototipado y no un asunto accesorio. Mantener los elementos organizados y registrados reduce interrupciones que no aportan valor técnico.</p>
<hr>
<h2>6. Síntesis</h2>

Categoría | Problema | Estado
-- | -- | --
Comunicación | Confusión entre bus I2C por hardware y software | Resuelto
Comunicación | Dependencias de compilación ausentes | Resuelto
Comunicación | Fallas de carga del programa | Resuelto
Sensado | Escala de frecuencia del sensor de luminosidad | Resuelto
Sensado | Zona ciega del sensor ultrasónico | Mitigado por validación de rango
Sensado | Sobrecalentamiento del módulo ultrasónico | Resuelto
Construcción | Recableado repetido | Asumido; corrección propuesta para versión futura
Construcción | Carcasas deterioradas | Asumido; corrección propuesta para versión futura
Construcción | Espacio interno reducido | Asumido; corrección propuesta para versión futura
Construcción | Ubicación de pulsadores | Asumido; corrección propuesta para versión futura
Recursos | Memoria de datos insuficiente | Resuelto
Logística | Pérdida de un sensor | Resuelto


<h2>7. Observación general</h2>
<p>La distribución de los problemas encontrados resulta ilustrativa: de los doce registrados, cinco corresponden a la construcción física y la logística, y no al diseño electrónico o al firmware.</p>
<p>Esta proporción no era la esperada al iniciar el proyecto. La expectativa inicial situaba la dificultad principal en la programación de la lógica de fusión, mientras que en la práctica el mayor consumo de tiempo provino de la disposición física de los componentes y sus consecuencias sobre el cableado.</p>
<p>El acoplamiento entre diseño físico y diseño eléctrico resultó ser el factor más subestimado del proceso, y constituye el aprendizaje transversal más relevante del desarrollo.</p></body></html><!--EndFragment-->
</body>
</html>
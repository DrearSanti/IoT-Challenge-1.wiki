# 13 - Conclusiones y Trabajo Futuro

---

## 1. Conclusiones

### 1.1 Sobre el cumplimiento del reto

Se desarrolló un prototipo funcional que mide en tiempo real el nivel de agua y las variables meteorológicas asociadas a la evaporación potencial, las combina mediante tres evaluaciones complementarias que producen juicios de riesgo interpretables, y emite alertas escalonadas por severidad de forma íntegramente local, sin recurrir a ninguna red de comunicaciones.

El prototipo se construyó como dispositivo cerrado en carcasa, con los transductores dispuestos según sus requisitos de exposición y la interfaz accesible al operador.

### 1.2 Sobre el valor de la fusión frente a la medición aislada

La conclusión técnica central del proyecto es que **el valor informativo del sistema no reside en ninguno de sus transductores individualmente, sino en la coincidencia temporal de sus lecturas**.

Un descenso de nivel bajo condiciones de calor extremo, aire seco y alta radiación constituye un evento cualitativamente distinto a un descenso de igual magnitud en condiciones frescas y húmedas, porque el primero anticipa una continuación acelerada de la pérdida.

Ningún transductor por separado captura esa distinción.

### 1.3 Sobre la normalización como requisito de la fusión multivariable

Combinar variables expresadas en unidades incompatibles exige una etapa previa de normalización.

Dividir cada variación por su propio umbral crítico convierte magnitudes heterogéneas en proporciones adimensionales comparables entre sí, y es lo que hace posible la suma ponderada. Sin ese paso, la operación carecería de significado físico.

### 1.4 Sobre la necesidad de salvaguardas fuera del agregado

Todo esquema de promediado ponderado puede diluir una señal crítica individual dentro del conjunto.

La incorporación de un umbral duro con precedencia sobre el índice compuesto corrige este modo de falla. Ninguna decisión de seguridad debe depender exclusivamente de un promedio.

### 1.5 Sobre el valor de un fundamento físico frente a umbrales empíricos

La incorporación del déficit de presión de vapor introdujo en el sistema la única componente cuyos valores de decisión cuentan con respaldo en la literatura, frente a los demás umbrales que fueron definidos por criterio del equipo.

Esta diferencia resultó instructiva: un mismo sistema puede combinar componentes con distinto grado de fundamentación, y reconocer esa diferencia explícitamente es preferible a presentar todos los umbrales como si tuvieran el mismo sustento.

### 1.6 Sobre la arquitectura de software en sistemas embebidos

La sustitución de esperas bloqueantes por temporizadores independientes produjo una mejora funcional directa y medible sobre la capacidad de detección del sistema.

En un microcontrolador de un solo hilo de ejecución, la concurrencia cooperativa no es una optimización estética sino un **requisito funcional** cuando distintos procesos operan en escalas temporales diferentes.

### 1.7 Sobre la gestión explícita de memoria

La arquitectura del microcontrolador empleado separa memoria de programa y memoria de datos, y las cadenas de texto se ubican por defecto en el recurso más escaso.

En sistemas con interfaz de usuario basada en texto, esta competencia por memoria debe gestionarse de forma explícita desde el diseño. Descubrirla cuando el compilador advierte implica rehacer trabajo ya hecho.

### 1.8 Sobre la referencia relativa frente a umbrales absolutos

Evaluar variaciones respecto a una línea base registrada por el operador otorga portabilidad al sistema entre sitios con condiciones normales distintas.

La contrapartida es que traslada al operador la responsabilidad de registrar esa referencia bajo condiciones representativas. Un registro efectuado en condiciones ya anómalas comprometería todas las alertas posteriores.

### 1.9 Sobre el acoplamiento entre diseño físico y diseño eléctrico

El aprendizaje transversal más relevante del desarrollo no fue de programación sino de proceso.

De los problemas registrados, una proporción considerable correspondió a la construcción física y no al diseño electrónico o al firmware. La expectativa inicial situaba la dificultad principal en la lógica de fusión; en la práctica, el mayor consumo de tiempo provino de la disposición física de los componentes y sus consecuencias sobre el cableado.

**Conclusión operativa:** definir la disposición física antes de cablear, y validar esa disposición mediante modelado antes de ejecutar operaciones irreversibles sobre el material.

### 1.10 Sobre el alcance real de la validación

El prototipo demuestra funcionamiento correcto bajo estimulación controlada. No demuestra exactitud metrológica ni capacidad verificada de detección de un evento real de sequía.

Esta distinción se considera parte integral de las conclusiones y no una limitación accesoria. Un sistema que señaliza cambios sin poder afirmar magnitudes es útil, pero solo si su alcance se declara con precisión.

---

## 2. Retos presentados durante el desarrollo

El detalle completo de los problemas enfrentados, con su diagnóstico y solución, se documenta en la página de problemas y soluciones. Esta sección recoge los retos de mayor alcance conceptual.

### 2.1 Distinción entre implementaciones de un mismo protocolo

Durante la puesta en marcha de la pantalla se produjo una situación aparentemente contradictoria: el dispositivo funcionaba con un programa pero el escáner de bus no lo detectaba.

La causa fue que ambos programas empleaban implementaciones distintas del mismo protocolo sobre pines físicamente diferentes. El reto no fue técnico en su solución, sino conceptual: reconocer que dos implementaciones del mismo protocolo pueden coexistir sobre hardware distinto.

**Aprendizaje:** ante resultados contradictorios, conviene verificar que ambas observaciones se refieran al mismo objeto físico antes de asumir que una es incorrecta.

### 2.2 Medición en el límite de resolución del instrumento

El transductor de luminosidad entregaba valores prácticamente constantes aunque la iluminación cambiara. El diagnóstico inicial apuntaba a un componente defectuoso.

La causa real era que la configuración de escala producía pulsos tan cortos que el microcontrolador operaba en su límite de resolución temporal. El valor repetitivo observado no era una lectura sino el mínimo medible.

**Aprendizaje:** un valor constante no siempre indica un transductor dañado. Puede indicar que el instrumento de medición, en este caso el propio microcontrolador, está en el límite de su capacidad.

### 2.3 Incompatibilidad entre escalas temporales

El reto de mayor alcance conceptual fue la incompatibilidad entre la escala temporal del fenómeno objetivo, del orden de semanas a meses, y el periodo disponible para desarrollo y validación, del orden de días.

Esta restricción no admite solución completa dentro del plazo. Se mitigó mediante una rutina de simulación acelerada que permite ejercitar la lógica de largo plazo, con la limitación de que verifica corrección funcional pero no adecuación fenomenológica.

### 2.4 Fundamentación de decisiones sin norma directamente aplicable

El equipo careció inicialmente de un criterio fundamentado para asignar importancia relativa a cada variable dentro del índice de riesgo.

La resolución consistió en estudiar la metodología del Sistema de Indicadores Hídricos del IDEAM y adoptar su estructura de dos ejes, distinguiendo entre indicadores de estado del recurso e indicadores de presión sobre él.

**Aprendizaje:** la ausencia de una norma directamente aplicable no impide fundamentar una decisión de diseño, siempre que la analogía metodológica se declare explícitamente como tal.

### 2.5 Consecuencias de las operaciones irreversibles

El deterioro de varias carcasas durante el proceso evidenció que las operaciones irreversibles sobre el material deben ejecutarse únicamente cuando el diseño está definido.

**Aprendizaje:** una etapa previa de modelado, aun sin herramientas especializadas, habría permitido validar la disposición antes de perforar.

---

## 3. Trabajo futuro

### 3.1 Prioridad alta

**Calibración metrológica.** Contrastar las lecturas de cada transductor contra instrumentos de referencia calibrados, caracterizando error sistemático y dispersión. Sin esta calibración el sistema no puede sustentar afirmaciones cuantitativas.

**Caracterización de la variabilidad natural del sitio.** Ejecutar registro continuo durante un periodo extendido sin actuación sobre las alertas, para establecer empíricamente los rangos normales y la variabilidad estacional del punto de instalación. Los umbrales definitivos deben derivarse de esta caracterización.

**Calibración del umbral de presión por altitud.** Las mediciones del prototipo registran valores sustancialmente distintos al valor de referencia a nivel del mar. El umbral debe ajustarse al promedio real del sitio.

**Calibración del factor de conversión luminosa.** Contrastar el índice del transductor contra un luxómetro para ajustar el factor de aproximación, o bien retirar la presentación en unidades aproximadas y conservar únicamente el índice relativo.

### 3.2 Mejoras de instrumentación

**Sensor de humedad de suelo.** Permitiría observar directamente el contenido de agua en el terreno, variable central en la caracterización de sequía agrícola y ausente en el prototipo actual.

**Pluviómetro.** La precipitación acumulada es la variable de entrada del sistema hídrico. Su ausencia constituye la carencia más significativa de la instrumentación actual: el sistema observa pérdidas pero no aportes.

**Anemómetro.** La velocidad del viento es el cuarto término de la ecuación de Penman-Monteith. Su incorporación permitiría calcular la evapotranspiración de referencia completa en lugar de únicamente su término aerodinámico.

**Piranómetro calibrado.** Sustituiría el índice relativo de luminosidad por una medición de irradiancia en unidades físicas.

**Reloj de tiempo real.** Permitiría asociar marca temporal absoluta a cada registro, habilitando análisis por hora del día y por estación, y eliminando la pérdida de referencia temporal ante corte de energía.

### 3.3 Mejoras de análisis

**Cálculo de evapotranspiración de referencia.** Con las variables adicionales, implementar el método completo de la Organización de las Naciones Unidas para la Alimentación y la Agricultura, obteniendo una magnitud comparable con la literatura.

**Índices meteorológicos estandarizados.** Con series de precipitación suficientemente extensas, calcular índices normalizados de precipitación reconocidos internacionalmente, lo que permitiría emitir juicios con validez meteorológica formal.

**Incorporación de la velocidad de cambio.** El índice actual pondera magnitudes de variación pero no su derivada temporal. Un descenso de determinada magnitud tiene implicaciones distintas si ocurre en una hora o en una semana.

**Validación retrospectiva contra series históricas.** Alimentar la lógica de detección con datos meteorológicos históricos de la región para verificar si habría identificado correctamente eventos de sequía documentados.

**Derivación estadística de umbrales.** Con una serie suficientemente extensa, sustituir los umbrales definidos por criterio experto por umbrales derivados de análisis estadístico, trasladando los coeficientes resultantes al firmware.

**Ajuste estacional de umbrales.** Los rangos normales de la región difieren entre temporada seca y temporada de lluvias. Umbrales diferenciados por periodo del año reducirían la tasa de falsas alertas.

### 3.4 Mejoras constructivas

**Carcasa fabricada por impresión tridimensional.** Permitiría dimensionar cada alojamiento según el componente correspondiente, mejorar el aprovechamiento del volumen interno y facilitar el desmontaje para mantenimiento.

**Protección ambiental.** Incorporación de juntas, sellos y pasacables para reducir la entrada de agua, con separación física entre la zona de transductores expuestos y la zona de electrónica de control.

**Reubicación de los elementos de entrada.** Los pulsadores deberían quedar a nivel de la superficie exterior o sobresalir ligeramente.

**Sustitución de la protoboard.** El uso de una placa de circuito impreso o perforada eliminaría gran parte de los conductores puente, reduciendo el volumen ocupado y el riesgo de conexiones intermitentes.

**Conectores modulares para los transductores.** Permitirían ajustar la posición de los transductores sin modificar el cableado interno.

**Etiquetado de conductores.** Facilitaría el diagnóstico y reduciría los errores de atribución de fallas documentados en la autoevaluación.

### 3.5 Mejoras de plataforma

**Autonomía energética.** Alimentación por panel solar con almacenamiento en batería, requisito para despliegue real en puntos de almacenamiento sin acceso a red eléctrica.

**Ampliación del histórico.** La migración a un microcontrolador con mayor capacidad de memoria, o la incorporación de almacenamiento en tarjeta, permitiría conservar series más extensas y registros individuales en lugar de únicamente promedios agregados.

**Conectividad opcional.** Fuera de la restricción del reto, la incorporación de comunicaciones permitiría agregar datos de múltiples nodos y construir una red de vigilancia distribuida. La alerta local debería permanecer funcionalmente autónoma, incorporando la conectividad como capa adicional y no como dependencia.

---

## 4. Balance final

El proyecto alcanzó un prototipo funcional que cumple los requisitos operativos del reto y que incorpora decisiones de diseño fundamentadas, incluyendo una componente con sustento en la literatura agrometeorológica.

Sus limitaciones están identificadas y documentadas: ausencia de calibración metrológica, validación bajo estimulación artificial, y umbrales que requieren ajuste con datos representativos del sitio.

El sistema, en su estado actual, **identifica condiciones ambientales y tendencias hídricas compatibles con un aumento del riesgo de sequía**. No declara sequía meteorológica, ni pretende hacerlo.

Esa formulación precisa del alcance es, junto con el prototipo mismo, el resultado del proyecto.

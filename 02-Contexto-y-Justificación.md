# 02 - Contexto y Justificación

## Contexto del problema

### Situación hidrológica de la región

Durante el año 2026, la confirmación oficial del inicio anticipado del Fenómeno de El Niño por parte del Gobierno Nacional y del Instituto de Hidrología, Meteorología y Estudios Ambientales extremó de forma drástica las vulnerabilidades ambientales, climáticas e hidrológicas de la región de la Sabana de Bogotá y del departamento de Cundinamarca.

La disponibilidad, regulación y acceso al agua dulce en esta zona representa hoy una amenaza crítica para la seguridad hídrica, el desarrollo agroindustrial y la salud pública de la población. Esta situación obedece a dos procesos concurrentes: la disminución persistente de las precipitaciones en las cuencas altas abastecedoras, y un incremento acelerado de la evaporación potencial asociado a la radiación solar.

### Municipios en riesgo extremo

En el ámbito departamental, los análisis institucionales de vulnerabilidad de la Corporación Autónoma Regional de Cundinamarca han identificado formalmente a veinte municipios de la región que se encuentran en nivel de riesgo extremo por desabastecimiento hídrico e incendios forestales, debido al agotamiento físico de sus fuentes superficiales y reservorios locales.

### Presión antrópica sobre los caudales

La crisis hídrica se ve agudizada en la sabana andina por dinámicas antrópicas y climáticas simultáneas. La sobredemanda de recursos hídricos para actividades industriales y distritos de riego ejerce una presión insostenible sobre los caudales ecológicos de los ríos de la provincia de Sabana Centro.

Adicionalmente, las autoridades distritales han tipificado dieciséis escenarios de riesgo crítico para la región metropolitana, entre los cuales el desabastecimiento crónico de agua potable y la caída crítica en los niveles de los embalses principales figuran como las amenazas de mayor impacto sistémico para la comunidad.

### El vacío que el proyecto atiende

Ante este panorama se ha ordenado la ejecución inmediata de planes de contingencia sectoriales orientados a robustecer el monitoreo hidrometeorológico continuo. Sin embargo, la topografía de la región y la velocidad con la que mutan estos eventos climáticos evidencian una carencia específica: no existen herramientas comunitarias locales capaces de cruzar variables atmosféricas y niveles hidráulicos de forma simultánea.

Este es precisamente el vacío que el presente proyecto atiende.

## Planteamiento del reto

Desarrollar un prototipo funcional de un sistema IoT de bajo costo para monitorear la disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento en la región Sabana Centro, y alertar rápidamente a la comunidad y autoridades locales ante niveles de desabastecimiento o sequía peligrosos.

### Pregunta guía

Cómo diseñar un sistema IoT que mida y analice en tiempo real el nivel y caudal del agua, la evaporación potencial y variables meteorológicas —radiación solar, temperatura, humedad y presión atmosférica— en la región Sabana Centro, que combine múltiples señales ambientales críticas mediante lógica de fusión para generar alertas válidas, y que emita alertas tempranas in situ a las autoridades locales de manera efectiva, sin el uso de redes de comunicación convencionales.

## Justificación

La pertinencia técnica del proyecto se sustenta en cuatro argumentos.

### Complementariedad frente a las redes institucionales

Un sistema distribuido de bajo costo no compite con la red de estaciones del IDEAM ni pretende sustituirla. La complementa operando en una escala distinta.

Las redes institucionales caracterizan el comportamiento hidrológico de una cuenca completa, con instrumentación calibrada y series históricas extensas. Un dispositivo instalado directamente sobre un reservorio comunitario mide el recurso que esa comunidad específica consume, en el punto exacto donde el desabastecimiento se materializa.

Esa diferencia de escala no es un detalle: una cuenca puede presentar indicadores agregados aceptables mientras un reservorio veredal particular se agota.

### Detección de eventos complejos mediante fusión de señales

El valor diferencial del sistema no reside en medir el nivel de agua, ni en medir la temperatura, ni en medir la radiación solar de forma independiente. Reside en detectar la coincidencia temporal de esas condiciones.

Un descenso de nivel bajo condiciones de calor extremo, aire seco y alta radiación constituye un escenario de riesgo cualitativamente distinto a un descenso de igual magnitud en condiciones frescas y húmedas. El primero anticipa una continuación acelerada de la pérdida por evaporación; el segundo puede corresponder a un consumo puntual que se recupera.

Ningún sensor por separado captura esa distinción. Solo la fusión de las cuatro señales permite emitir un juicio de riesgo que incorpore el contexto meteorológico en el que ocurre la variación del nivel.

### Autonomía operativa frente a la infraestructura de telecomunicaciones

La topografía de la región y la cobertura desigual de redes móviles hacen que cualquier solución dependiente de conectividad presente puntos ciegos precisamente en las zonas rurales más vulnerables.

Un sistema que emite su alerta localmente funciona con independencia de la infraestructura de telecomunicaciones. Esta característica, además de responder a la restricción explícita del enunciado, elimina costos recurrentes de comunicaciones y suprime un modo de falla completo: la alerta no puede perderse por caída de red.

### Anticipación como condición de la respuesta

La finalidad última del sistema no es registrar que el agua se agotó, sino advertir que se está agotando con tiempo suficiente para actuar.

La detección temprana de tasas anómalas de descenso bajo condiciones de calor extremo permite a las comunidades rurales y autoridades locales tomar decisiones de racionamiento y protección de manera anticipada, en lugar de reactiva. Esa diferencia temporal es lo que separa una medida de gestión planificada de una emergencia.

## Alcance del proyecto

El presente challenge comprende el diseño, desarrollo, implementación y validación de un prototipo funcional a escala de laboratorio.

Se encuentra dentro del alcance la integración de sensores, el desarrollo de la lógica de fusión multivariable, la implementación de la notificación in situ y la validación experimental del funcionamiento bajo condiciones controladas.

Se encuentra fuera del alcance la calibración metrológica certificada de los sensores, el despliegue en campo, la validación contra un evento real de sequía y la construcción de un encerramiento apto para operación a la intemperie. Estas líneas se documentan como trabajo futuro.

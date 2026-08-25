# 11 - Modelo de Negocio

Esta página desarrolla el modelo de negocio asociado al prototipo, conforme a lo requerido en los entregables del reto.

---

## 1. Propuesta de valor

El sistema ofrece a comunidades rurales y autoridades locales de la región Sabana Centro la capacidad de **anticipar eventos de desabastecimiento hídrico** mediante vigilancia continua y local de sus propios puntos de almacenamiento, con independencia de infraestructura de telecomunicaciones y a un costo de adquisición accesible sin financiación institucional.

La propuesta no compite con la red de monitoreo del IDEAM. Se posiciona en el vacío que esa red no cubre.

| Dimensión | Red institucional | Este sistema |
|---|---|---|
| Escala de observación | Cuenca hidrográfica | Punto de almacenamiento individual |
| Latencia de la información | Consolidación periódica | Inmediata en sitio |
| Dependencia de infraestructura | Red de comunicaciones | Ninguna |
| Costo por punto de medición | Elevado | Reducido |
| Validez oficial de los datos | Certificada | Indicativa |

Una cuenca puede presentar indicadores agregados aceptables mientras un reservorio veredal particular se agota. Esa diferencia de escala es el espacio que ocupa la propuesta.

---

## 2. Segmentos de cliente

### 2.1 Segmento primario

**Juntas de acción comunal y acueductos veredales** de los municipios identificados por la Corporación Autónoma Regional de Cundinamarca en nivel de riesgo extremo de desabastecimiento.

Estas organizaciones administran directamente puntos de almacenamiento y carecen de instrumentación propia. Su capacidad de decisión sobre racionamiento es inmediata, lo que hace que la información local tenga valor operativo directo.

### 2.2 Segmento secundario

**Unidades municipales de gestión del riesgo**, que requieren información local para activar protocolos de racionamiento con base empírica y no únicamente por indicación regional.

### 2.3 Segmento terciario

**Distritos de riego y usuarios agroindustriales**, cuya demanda ejerce presión sobre los caudales de la provincia. Este segmento tiene incentivo económico directo en anticipar restricciones, dado que una interrupción no prevista del suministro afecta su producción.

---

## 3. Estructura de costos

| Categoría | Descripción | Naturaleza |
|---|---|---|
| Materiales | Componentes electrónicos, carcasa y elementos de montaje | Variable por unidad |
| Ensamblaje | Mano de obra de armado y calibración inicial | Variable por unidad |
| Instalación | Desplazamiento y montaje en sitio | Variable por unidad |
| Capacitación | Formación a operadores comunitarios en interpretación de alertas | Semivariable |
| Mantenimiento | Reposición de componentes expuestos y recalibración periódica | Recurrente |
| Desarrollo | Diseño del firmware y de la solución | Fijo, no recurrente |

La estructura es **intensiva en costo variable por unidad y ligera en costo fijo**, característica favorable para un despliegue incremental: no requiere una inversión inicial elevada que deba amortizarse con un volumen mínimo.

### Costo de materiales del prototipo

| Componente | Costo aproximado (COP) |
|---|---|
| Arduino UNO R3 | [Completar] |
| BME280 | [Completar] |
| AJ-SR04M | [Completar] |
| TCS230 | [Completar] |
| LCD 16x2 con expansor I2C | [Completar] |
| Buzzer activo | [Completar] |
| LEDs, resistencias y pulsadores | [Completar] |
| Carcasa plástica | [Completar] |
| Protoboard y cableado | [Completar] |
| **Total** | **[Completar]** |

---

## 4. Fuentes de ingreso y modelos de sostenibilidad

### 4.1 Venta directa de unidad

Comercialización del dispositivo ensamblado y calibrado a organizaciones comunitarias.

**Ventaja:** modelo simple, ingreso inmediato.
**Limitación:** no genera ingreso recurrente ni asegura el mantenimiento posterior.

### 4.2 Proyecto institucional

Contratación por parte de alcaldías o de la autoridad ambiental regional para el despliegue de una red de nodos en municipios priorizados, financiado con recursos de los planes de contingencia sectoriales.

**Ventaja:** volumen y financiación asegurada.
**Limitación:** dependiente de ciclos presupuestales y procesos de contratación pública.

### 4.3 Código abierto con servicio

Liberación del diseño y el firmware bajo licencia abierta, con generación de ingresos por servicios de ensamblaje, instalación, calibración y capacitación.

**Ventaja:** maximiza el alcance social y es coherente con la naturaleza del problema atendido. Permite que comunidades con capacidad técnica repliquen el sistema sin costo de licencia.
**Limitación:** el ingreso depende enteramente de la prestación de servicios.

### 4.4 Cooperación internacional

Financiación por organismos multilaterales u organizaciones no gubernamentales con líneas de trabajo en seguridad hídrica y adaptación al cambio climático.

**Ventaja:** compatible con el carácter social del proyecto.
**Limitación:** ciclos de financiación por convocatoria, no sostenidos.

### Modelo recomendado

El **modelo de código abierto con servicio** resulta el más coherente con el problema atendido. Un sistema de alerta temprana ante desabastecimiento hídrico en comunidades vulnerables no debería tener su replicación limitada por un costo de licencia.

Bajo este modelo, el valor comercial no reside en el diseño sino en la capacidad de instalarlo, calibrarlo y sostenerlo correctamente, que son precisamente las actividades que el proyecto identificó como críticas durante su desarrollo.

---

## 5. Ventajas competitivas

**Costo de adquisición:** de uno a dos órdenes de magnitud inferior al de una estación hidrometeorológica comercial.

**Independencia de conectividad:** elimina costos recurrentes de comunicaciones y garantiza funcionamiento en zonas sin cobertura, que son precisamente las de mayor vulnerabilidad.

**Juicio de riesgo interpretable:** el sistema no entrega únicamente lecturas crudas que requerirían análisis experto, sino un estado de riesgo codificado por color y un índice porcentual. La información es accionable sin formación técnica.

**Fundamento físico en la evaluación de demanda evaporativa:** la incorporación del déficit de presión de vapor otorga a una componente del sistema un sustento en la literatura agrometeorológica, no únicamente en criterios definidos por el equipo.

**Componentes estándar de amplia disponibilidad:** permite reparación y reposición local sin dependencia de un proveedor único ni de importación.

**Diseño replicable:** la construcción no requiere fabricación especializada ni herramienta industrial.

---

## 6. Limitaciones del modelo

**Ausencia de certificación metrológica:** restringe el uso de los datos a fines de alerta comunitaria. No pueden sustentar decisiones administrativas formales ni declaratorias de emergencia.

**Imposibilidad de monetizar datos:** la ausencia de conectividad, impuesta como restricción del reto, impide construir un modelo basado en agregación y venta de información, que constituye la fuente de ingreso recurrente habitual en soluciones de Internet de las Cosas comerciales.

**Dependencia de capacidad local de mantenimiento:** la sostenibilidad requiere que las organizaciones comunitarias puedan realizar mantenimiento básico. Esto convierte el componente de capacitación en un factor crítico y no accesorio.

**Requisito de calibración por sitio:** el sistema evalúa variaciones respecto a una línea base que el operador debe registrar correctamente. Un registro efectuado bajo condiciones ya anómalas comprometería la validez de las alertas posteriores.

---

## 7. Barreras de entrada y riesgos

| Riesgo | Descripción | Mitigación posible |
|---|---|---|
| Abandono del dispositivo | Un sistema que requiere mantenimiento puede dejar de usarse tras la instalación | Capacitación y diseño que minimice intervención |
| Pérdida de confianza por falsas alertas | Umbrales mal calibrados generarían alertas frecuentes que el usuario terminaría ignorando | Caracterización previa de la variabilidad del sitio |
| Deterioro por exposición ambiental | La carcasa actual no es estanca | Rediseño con sellado adecuado |
| Vandalismo o sustracción | Dispositivo instalado en zona sin vigilancia | Anclaje físico y bajo valor de reventa de los componentes |
| Dependencia de un integrante | Conocimiento concentrado en quien instaló el sistema | Documentación de operación en lenguaje no técnico |

El riesgo de **pérdida de confianza por falsas alertas** es el más relevante desde la perspectiva del modelo de negocio. Un sistema de alerta que el usuario aprende a ignorar tiene valor nulo, con independencia de su corrección técnica.

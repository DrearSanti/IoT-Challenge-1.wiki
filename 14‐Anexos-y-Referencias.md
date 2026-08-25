# 14 - Anexos y Referencias

---

## 1. Roles, actividades y contribuciones del equipo

Esta sección documenta de forma explícita la participación de cada integrante, conforme a lo requerido en el enunciado del reto.

### Esteban Sequeda

**Rol principal:** [Completar: descripción breve del rol asumido, por ejemplo "Desarrollo de firmware" o "Construcción física y montaje"]

**Actividades ejecutadas:**

- [Completar: actividad concreta ejecutada]
- [Completar: actividad concreta ejecutada]
- [Completar: actividad concreta ejecutada]

**Contribuciones específicas a la solución:**

- [Completar: aporte identificable en el resultado final, por ejemplo "diseño de la estructura de navegación del menú" o "definición de los umbrales de la evaluación por periodo"]

### Santiago Pulido

**Rol principal:** [Completar: descripción breve del rol asumido]

**Actividades ejecutadas:**

- [Completar: actividad concreta ejecutada]
- [Completar: actividad concreta ejecutada]
- [Completar: actividad concreta ejecutada]

**Contribuciones específicas a la solución:**

- [Completar: aporte identificable en el resultado final]

### Santiago Escobar

**Rol principal:** [Completar: descripción breve del rol asumido]

**Actividades ejecutadas:**

- [Completar: actividad concreta ejecutada]
- [Completar: actividad concreta ejecutada]
- [Completar: actividad concreta ejecutada]

**Contribuciones específicas a la solución:**

- [Completar: aporte identificable en el resultado final]

### Actividades conjuntas

- [Completar: actividades ejecutadas por todo el equipo, por ejemplo sesiones de depuración conjunta o definición de la lógica de evaluación]

### Matriz de responsabilidades

Indicar en cada fila quién asumió la responsabilidad principal y quién apoyó.

| Actividad | Responsable principal | Apoyo |
|---|---|---|
| Investigación del contexto y normativa | [Completar] | [Completar] |
| Selección de componentes | [Completar] | [Completar] |
| Diseño del esquema eléctrico | [Completar] | [Completar] |
| Construcción de la carcasa y montaje | [Completar] | [Completar] |
| Cableado y verificación de conexiones | [Completar] | [Completar] |
| Desarrollo del firmware | [Completar] | [Completar] |
| Diseño de la lógica de fusión | [Completar] | [Completar] |
| Implementación del histórico y persistencia | [Completar] | [Completar] |
| Diseño de la interfaz de usuario | [Completar] | [Completar] |
| Ejecución del protocolo de pruebas | [Completar] | [Completar] |
| Elaboración de la documentación | [Completar] | [Completar] |
| Producción del video demostrativo | [Completar] | [Completar] |

---

## 2. Código fuente

El código fuente completo y documentado se encuentra en el directorio `codigo` del repositorio.

### 2.1 Archivos entregados

| Archivo | Descripción |
|---|---|
| [Completar: nombre del archivo principal] | Firmware completo del sistema |
| [Completar] | Utilidad de diagnóstico del bus I2C |
| [Completar] | Validación aislada de la pantalla |
| [Completar] | Validación del sensor meteorológico |
| [Completar] | Validación del transductor ultrasónico |
| [Completar] | Validación del transductor de luminosidad |

[Completar: agregar o retirar filas según los archivos que efectivamente se suban al repositorio.]

### 2.2 Librerías requeridas

| Librería | Autor | Función |
|---|---|---|
| Wire | Integrada en el entorno de Arduino | Comunicación por bus I2C de hardware |
| EEPROM | Integrada en el entorno de Arduino | Acceso a la memoria no volátil interna |
| LiquidCrystal_I2C | Frank de Brabander | Control de la pantalla mediante expansor de puertos |
| Adafruit BME280 Library | Adafruit | Interfaz con el sensor meteorológico |
| Adafruit Unified Sensor | Adafruit | Capa de abstracción requerida por la anterior |

### 2.3 Instrucciones de compilación

1. Instalar el entorno de desarrollo de Arduino.
2. Instalar las cinco librerías relacionadas mediante el gestor de bibliotecas.
3. Seleccionar la placa Arduino UNO en el menú de herramientas.
4. Seleccionar el puerto correspondiente al dispositivo conectado.
5. Verificar que la dirección del expansor de la pantalla configurada en el código coincida con la del módulo empleado.
6. Compilar y cargar.

### 2.4 Consumo de recursos

| Recurso | Utilizado | Disponible | Porcentaje |
|---|---|---|---|
| Memoria de programa | [Completar: valor reportado por el IDE al compilar] | 32256 bytes | [Completar] |
| Memoria de datos | [Completar: valor reportado por el IDE al compilar] | 2048 bytes | [Completar] |
| Memoria no volátil | Aproximadamente 101 bytes | 1024 bytes | Aproximadamente 10 % |

[Completar: el IDE reporta estos valores en las dos últimas líneas del panel inferior al terminar la compilación. Copiar los números exactos.]

---

## 3. Registro fotográfico

### 3.1 Prototipo terminado

[Completar: insertar fotografías generales del prototipo terminado, cerrado y en operación.]

### 3.2 Proceso de construcción

[Completar: insertar fotografías del proceso de montaje, incluyendo el interior de la carcasa y las etapas intermedias del cableado.]

### 3.3 Estados del sistema

[Completar: insertar fotografías del semáforo en cada uno de sus estados, si se dispone de ellas.]

### 3.4 Pantallas de la interfaz

[Completar: insertar capturas de la pantalla en las distintas vistas del menú.]

---

## 4. Registros de traza de diagnóstico

[Completar: insertar capturas del monitor serial correspondientes a la secuencia de arranque, el escaneo del bus I2C, la operación normal y las transiciones de estado.]

---

## 5. Video demostrativo

**Enlace:** [Completar: enlace al video, alojado de forma que se reproduzca directamente en la plataforma de entrega sin necesidad de descarga]

**Duración:** Máximo cinco minutos

**Contenido cubierto:**

- Presentación del problema y de la solución propuesta
- Recorrido por el prototipo y sus componentes
- Demostración de la secuencia de arranque y autodiagnóstico
- Navegación de la interfaz de usuario
- Registro de la línea base de referencia
- Demostración de las transiciones del semáforo ante estimulación de variables
- Demostración de la alarma sonora
- Demostración de la vista de demanda evaporativa y del modo de simulación

Los tres integrantes participan en el video con cámara encendida, conforme al requisito del enunciado.

---

## 6. Material complementario

[Completar: relacionar cualquier archivo adicional incluido en el entregable, por ejemplo hojas de cálculo con datos de pruebas, archivos de simulación o documentos de referencia.]

---

## 7. Referencias

### 7.1 Contexto del problema

[1] Ministerio de Ambiente y Desarrollo Sostenible, "Gobierno confirma inicio del fenómeno de El Niño y alerta sobre su alcance," Minambiente, Bogotá, Colombia, Jun. 2026. [En línea]. Disponible: https://www.minambiente.gov.co/gobierno-confirma-inicio-del-fenomeno-de-el-nino-y-alerta-sobre-su-alcance/

[2] Caracol Radio, "Fenómeno del Niño: los municipios en Cundinamarca con mayor riesgo de desabastecimiento de agua," Caracol Radio Bogotá, Jun. 16, 2026. [En línea]. Disponible: https://caracol.com.co/2026/06/16/fenomeno-del-nino-los-municipios-en-cundinamarca-con-mayor-riesgo-de-desabastecimiento-de-agua/

[3] Infobae, "Fenómeno de El Niño en Colombia: estos son los 16 escenarios de riesgo que podría vivir Bogotá," Infobae Colombia, Jul. 08, 2026. [En línea]. Disponible: https://www.infobae.com/colombia/2026/07/08/fenomeno-de-el-nino-en-colombia-estos-son-los-16-escenarios-de-riesgo-que-podria-vivir-bogota/

[4] Gobernación de Cundinamarca, "Plan de Contingencia para el Fenómeno de El Niño," Unidad Administrativa Especial para la Gestión del Riesgo de Desastres, Bogotá, Colombia, Informe técnico, 2026.

### 7.2 Metodología de indicadores hídricos

[5] Instituto de Hidrología, Meteorología y Estudios Ambientales, "Índice de Aridez," IDEAM, Bogotá, Colombia. [En línea]. Disponible: https://www.ideam.gov.co/atencion-y-servicios-a-la-ciudadania/glosario/indice-de-aridez-ia

[6] Instituto de Hidrología, Meteorología y Estudios Ambientales, "Índice de Vulnerabilidad al Desabastecimiento Hídrico," IDEAM, Bogotá, Colombia. [En línea]. Disponible: https://ideam.gov.co/atencion-y-servicios-a-la-ciudadania/glosario/indice-de-vulnerabilidad-al-desabastecimiento-hidrico-ivh

[7] Instituto de Hidrología, Meteorología y Estudios Ambientales, "Hoja metodológica del indicador Índice de Vulnerabilidad Hídrica por desabastecimiento," Estudio Nacional del Agua, Bogotá, Colombia. [En línea]. Disponible: https://bart.ideam.gov.co/indiecosistemas/ind/agua/hm/HM_IVH.pdf

[8] Instituto de Hidrología, Meteorología y Estudios Ambientales, "Sistema de Indicadores Hídricos," IDEAM, Bogotá, Colombia. [En línea]. Disponible: http://www.ideam.gov.co/web/agua/indicadores1

[9] Instituto de Hidrología, Meteorología y Estudios Ambientales, "Estudio Nacional del Agua," IDEAM, Bogotá, Colombia. [En línea]. Disponible: https://www.ideam.gov.co/file-download/download/public/2810

### 7.3 Fundamento agrometeorológico

[10] R. G. Allen, L. S. Pereira, D. Raes y M. Smith, "Crop evapotranspiration: Guidelines for computing crop water requirements," FAO Irrigation and Drainage Paper 56, Organización de las Naciones Unidas para la Alimentación y la Agricultura, Roma, Italia, 1998.

[11] O. Tetens, "Über einige meteorologische Begriffe," Zeitschrift für Geophysik, vol. 6, pp. 297-309, 1930.

### 7.4 Documentación técnica de componentes

[12] Bosch Sensortec, "BME280: Combined humidity and pressure sensor," Hoja de datos, Reutlingen, Alemania.

[13] Texas Advanced Optoelectronic Solutions, "TCS230 Programmable Color Light-to-Frequency Converter," Hoja de datos.

[14] Microchip Technology, "ATmega328P: 8-bit AVR Microcontroller with 32K Bytes In-System Programmable Flash," Hoja de datos.

[15] [Completar: hoja de datos del módulo AJ-SR04M, si se dispone de ella]

### 7.5 Referencias adicionales

[Completar: agregar cualquier fuente adicional consultada por el equipo durante el desarrollo, incluyendo documentación de librerías, tutoriales técnicos o material del curso.]

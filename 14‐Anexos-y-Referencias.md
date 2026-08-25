# 14 - Anexos y Referencias

---

## 1. Roles, actividades y contribuciones del equipo

Esta sección documenta la participación de cada integrante, conforme a lo requerido en el enunciado del reto.

### Esteban Sequeda

**Rol principal:** Construcción física y montaje del prototipo

**Actividades ejecutadas:**

- Selección y adaptación de la carcasa, incluyendo el trazado y ejecución de las perforaciones para pantalla, indicadores, pulsadores y transductores externos.
- Montaje y fijación de los componentes sobre la carcasa.
- Ejecución del cableado interno y de sus sucesivas reorganizaciones.
- Verificación de continuidad de las conexiones durante las etapas de diagnóstico.
- Registro fotográfico del proceso de construcción y del prototipo terminado.

**Contribuciones específicas a la solución:**

- Definición de la disposición física de los componentes según sus requisitos de exposición y protección.
- Identificación de las limitaciones constructivas documentadas en la página de problemas y soluciones.

### Santiago Pulido

**Rol principal:** Investigación técnica y fundamentación metodológica

**Actividades ejecutadas:**

- Investigación del contexto hidrológico regional y de las fuentes institucionales sobre el fenómeno de El Niño.
- Estudio de la metodología del Sistema de Indicadores Hídricos del IDEAM.
- Investigación del fundamento agrometeorológico del déficit de presión de vapor.
- Definición de los umbrales de decisión de las tres evaluaciones de riesgo.
- Elaboración del modelo de negocio asociado a la solución.

**Contribuciones específicas a la solución:**

- Fundamentación de la ponderación de variables mediante analogía con la estructura de dos ejes del Índice de Vulnerabilidad al Desabastecimiento Hídrico.
- Incorporación del déficit de presión de vapor como fundamento físico de la estimación de demanda evaporativa.

### Santiago Escobar

**Rol principal:** Desarrollo de firmware e integración de subsistemas

**Actividades ejecutadas:**

- Desarrollo del firmware completo, incluyendo adquisición, lógica de fusión, persistencia e interfaz de usuario.
- Integración incremental de cada transductor sobre el sistema previamente validado.
- Diagnóstico y resolución de las fallas de comunicación, sensado y recursos documentadas.
- Ejecución del protocolo de pruebas y registro de la traza de diagnóstico.
- Elaboración de la documentación técnica.

**Contribuciones específicas a la solución:**

- Diseño de la arquitectura de muestreo no bloqueante con temporizadores independientes.
- Diseño de la estructura jerárquica de navegación mediante discriminación temporal en los pulsadores.
- Implementación de la persistencia del histórico y de la optimización de memoria de datos.

### Actividades conjuntas

- Definición del alcance de la solución y selección de los componentes.
- Discusión y validación de los criterios de decisión de las tres evaluaciones de riesgo.
- Sesiones conjuntas de depuración ante fallas de origen no evidente.
- Revisión de la documentación técnica.
- Producción del video demostrativo.

### Matriz de responsabilidades

| Actividad | Responsable principal | Apoyo |
|---|---|---|
| Investigación del contexto y normativa | Santiago Pulido | Santiago Escobar |
| Selección de componentes | Equipo completo | — |
| Diseño del esquema eléctrico | Santiago Escobar | Esteban Sequeda |
| Construcción de la carcasa y montaje | Esteban Sequeda | Santiago Pulido |
| Cableado y verificación de conexiones | Esteban Sequeda | Santiago Escobar |
| Desarrollo del firmware | Santiago Escobar | — |
| Diseño de la lógica de fusión | Santiago Pulido | Santiago Escobar |
| Implementación del histórico y persistencia | Santiago Escobar | — |
| Diseño de la interfaz de usuario | Santiago Escobar | Esteban Sequeda |
| Ejecución del protocolo de pruebas | Santiago Escobar | Equipo completo |
| Elaboración de la documentación | Santiago Escobar | Santiago Pulido |
| Modelo de negocio | Santiago Pulido | — |
| Producción del video demostrativo | Equipo completo | — |

---

## 2. Código fuente

El código fuente completo y documentado se encuentra en el directorio `codigo` del repositorio.

### 2.1 Archivos entregados

| Archivo | Descripción |
|---|---|
| `monitor_hidrico_final.ino` | Firmware completo del sistema, con las tres evaluaciones de riesgo, la persistencia del histórico y la interfaz de usuario |
| `i2c_scanner.ino` | Utilidad de diagnóstico que recorre el espacio de direcciones del bus I2C e identifica los dispositivos presentes |
| `prueba_01_lcd.ino` | Validación aislada de la pantalla, con detección automática de la dirección del expansor y cuatro pruebas visuales |
| `prueba_02_lcd_bme280.ino` | Validación de coexistencia de la pantalla y el sensor meteorológico sobre el bus compartido |
| `prueba_03_ajsr04m.ino` | Validación del transductor ultrasónico con discriminación de la zona ciega |
| `prueba_04_tcs230.ino` | Validación y calibración del transductor de luminosidad, con representación gráfica de la respuesta en la traza de diagnóstico |

### 2.2 Librerías requeridas

| Librería | Autor | Función |
|---|---|---|
| Wire | Integrada en el entorno de Arduino | Comunicación por bus I2C de hardware |
| EEPROM | Integrada en el entorno de Arduino | Acceso a la memoria no volátil interna |
| LiquidCrystal_I2C | Frank de Brabander | Control de la pantalla mediante expansor de puertos |
| Adafruit BME280 Library | Adafruit | Interfaz con el sensor meteorológico |
| Adafruit Unified Sensor | Adafruit | Capa de abstracción requerida por la librería anterior |

### 2.3 Instrucciones de compilación y carga

1. Instalar el entorno de desarrollo de Arduino.
2. Abrir el gestor de bibliotecas e instalar las tres librerías externas relacionadas. La capa de abstracción de Adafruit se instala automáticamente al aceptar las dependencias de la librería del sensor meteorológico.
3. Seleccionar la placa Arduino UNO en el menú de herramientas.
4. Seleccionar el puerto correspondiente al dispositivo conectado. El número asignado por el sistema operativo puede variar entre sesiones.
5. Ejecutar previamente el programa de diagnóstico del bus I2C para confirmar la dirección del expansor de la pantalla, y ajustarla en el firmware principal si difiere de la configurada.
6. Compilar y cargar.

**Consideración sobre la primera ejecución:** la memoria no volátil de un microcontrolador nunca utilizado contiene valores de fábrica. El firmware los detecta mediante el campo de validez de cada registro y los trata como casillas vacías, por lo que no se requiere ninguna inicialización manual.

**Consideración para demostración:** la duración del periodo de acumulación del histórico está configurada en su valor real. Para demostrar la lógica de largo plazo sin esperar los ciclos completos, se puede reducir temporalmente esa constante, o bien emplear la opción de simulación disponible en el menú.

### 2.4 Consumo de recursos

| Recurso | Utilizado | Disponible | Porcentaje |
|---|---|---|---|
| Memoria de programa | [Completar con el valor que reporta el IDE al compilar] | 32256 bytes | [Completar] |
| Memoria de datos | [Completar con el valor que reporta el IDE al compilar] | 2048 bytes | [Completar] |
| Memoria no volátil | Aproximadamente 101 bytes | 1024 bytes | Aproximadamente 10 % |

El consumo de memoria no volátil corresponde a cuatro registros de periodo de veinticinco bytes cada uno, más el puntero del buffer circular. El margen disponible permitiría ampliar el histórico a un número considerablemente mayor de periodos si el resto de recursos lo permitiera.

---

## 3. Registro fotográfico

### 3.1 Prototipo terminado

Las fotografías del prototipo terminado, incluyendo la vista frontal de la interfaz, la disposición de los transductores externos y el montaje interno, se encuentran en la página de diseño de hardware.

### 3.2 Proceso de construcción

Las fotografías correspondientes al proceso de construcción, incluyendo las carcasas descartadas y las etapas intermedias del cableado, se encuentran en la página de problemas y soluciones.

### 3.3 Estados del sistema y pantallas de la interfaz

Las capturas de la pantalla en sus distintas vistas y del sistema en sus estados de alerta se encuentran en la página de pruebas y resultados.

---

## 4. Registros de traza de diagnóstico

Los registros de la traza de diagnóstico correspondientes a la secuencia de arranque, el escaneo del bus I2C, la operación normal y las transiciones de estado se encuentran en la página de pruebas y resultados.

---

## 5. Video demostrativo

**Enlace:** [Completar con el enlace al video, alojado de forma que se reproduzca directamente en la plataforma de entrega sin requerir descarga]

**Duración:** Máximo cinco minutos

**Contenido cubierto:**

- Presentación del problema y de la solución propuesta
- Recorrido por el prototipo y sus componentes
- Demostración de la secuencia de arranque y del autodiagnóstico de transductores e indicadores
- Navegación de la interfaz de usuario mediante los dos pulsadores
- Registro de la línea base de referencia
- Demostración de las transiciones del semáforo ante estimulación de las variables
- Demostración de la alarma sonora en condición crítica
- Demostración de la vista de demanda evaporativa con el déficit de presión de vapor
- Demostración del modo de simulación acelerada

Los tres integrantes participan en el video con cámara encendida, conforme al requisito del enunciado.

---

## 6. Material complementario

| Material | Descripción |
|---|---|
| Esquemático de conexiones | Diagrama del circuito completo, disponible en la página de diseño de hardware |
| Programas de diagnóstico | Los cinco programas de validación por subsistema relacionados en la sección 2.1 |
| Guía de recableado | Documento de referencia con el procedimiento ordenado de montaje y la tabla de diagnóstico de fallas comunes |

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

### 7.5 Documentación de librerías

[15] Adafruit Industries, "Adafruit BME280 Library," Repositorio de software. [En línea]. Disponible: https://github.com/adafruit/Adafruit_BME280_Library

[16] Adafruit Industries, "Adafruit Unified Sensor Driver," Repositorio de software. [En línea]. Disponible: https://github.com/adafruit/Adafruit_Sensor

[17] F. de Brabander, "LiquidCrystal_I2C: Arduino library for the LCD with I2C interface," Repositorio de software. [En línea]. Disponible: https://github.com/johnrickman/LiquidCrystal_I2C

[18] Arduino, "Arduino Reference: Language, functions and libraries," Documentación oficial. [En línea]. Disponible: https://www.arduino.cc/reference/en/

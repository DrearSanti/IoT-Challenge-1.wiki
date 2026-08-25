# Challenge #1 – Sistema IoT de Monitoreo y Alerta Temprana por Escasez Hídrica

## Introducción

En este challenge se diseñó, desarrolló e implementó un prototipo funcional de un sistema IoT de bajo costo para el monitoreo de disponibilidad y escasez de agua en puntos críticos de suministro y almacenamiento de la región Sabana Centro, en el departamento de Cundinamarca.

El sistema integra la medición continua de una variable hidráulica, el nivel de almacenamiento, con variables meteorológicas asociadas a la evaporación potencial: temperatura, humedad relativa, presión atmosférica y radiación solar. Estas señales heterogéneas se combinan mediante una lógica de fusión que produce un índice de riesgo compuesto, a partir del cual el sistema determina un estado de alerta escalonado en tres niveles.

Se abordaron conceptos fundamentales de sistemas embebidos como la comunicación por bus I2C, el muestreo no bloqueante mediante temporizadores independientes, la persistencia de datos en memoria no volátil y el diseño de interfaces de usuario sobre recursos limitados.

La notificación al usuario ocurre íntegramente in situ, sin depender de ninguna red de comunicaciones, atendiendo la restricción operativa establecida en el enunciado del reto y respondiendo al contexto real de las zonas rurales de la región, donde la cobertura de telecomunicaciones es desigual.

## Objetivos

### Objetivo General

Diseñar, implementar y validar un prototipo funcional de sistema IoT de bajo costo capaz de monitorear en tiempo real la disponibilidad de agua y las condiciones meteorológicas asociadas a la evaporación potencial, y de emitir alertas tempranas de forma autónoma sin uso de redes de comunicación convencionales.

### Objetivos Específicos

- Seleccionar e integrar un conjunto de sensores capaz de medir nivel de agua y variables meteorológicas críticas sobre un microcontrolador de recursos limitados.
- Implementar una lógica de fusión multivariable que combine señales expresadas en unidades heterogéneas en un índice de riesgo único e interpretable.
- Fundamentar la ponderación de las variables con base en la metodología del Sistema de Indicadores Hídricos del IDEAM.
- Diseñar un sistema de notificación in situ con redundancia de canales visual y sonoro.
- Implementar persistencia de datos históricos que permita distinguir un evento puntual de un régimen sostenido de sequía.
- Desarrollar una interfaz de usuario local navegable con recursos de entrada mínimos.
- Validar experimentalmente el funcionamiento del prototipo mediante un protocolo de integración incremental.

## Arquitectura del Sistema

A continuación se presenta la arquitectura general del prototipo, organizada en cuatro capas funcionales:

[Insertar diagrama de bloques del sistema]

## Descripción General

El sistema está compuesto por cuatro capas principales:

- **Capa de sensado:** integra el sensor BME280 para temperatura, humedad relativa y presión atmosférica sobre bus I2C; el sensor ultrasónico AJ-SR04M para la medición del nivel de agua; y el sensor TCS230 como proxy de radiación solar.
- **Capa de procesamiento:** un microcontrolador Arduino UNO R3 ejecuta la adquisición no bloqueante, la lógica de fusión, la evaluación de tendencias históricas y la gestión de la persistencia en EEPROM.
- **Capa de notificación:** una pantalla LCD de 16x2 caracteres presenta las variables en tiempo real, y un semáforo de LEDs codifica el estado de riesgo por color.
- **Capa de interacción:** dos pulsadores permiten navegar una estructura jerárquica de menús mediante discriminación entre pulsación breve y sostenida.

Adicionalmente, el sistema implementa dos evaluaciones de riesgo que operan en paralelo sobre escalas temporales distintas: un índice ponderado en tiempo real que gobierna el semáforo, y una evaluación booleana sobre promedios de periodo que determina la alerta de sequía de largo plazo.

## Navegación de la Wiki

- [[Resumen General, Motivación y Justificación](https://claude.ai/chat/1.-Resumen-General)](1.-Resumen-General)
- [[Solución Propuesta](https://claude.ai/chat/2.-Solucion-Propuesta)](2.-Solucion-Propuesta)
- [[Configuración Experimental, Resultados y Análisis](https://claude.ai/chat/3.-Configuracion-Experimental)](3.-Configuracion-Experimental)
- [[Autoevaluación del Protocolo de Pruebas](https://claude.ai/chat/4.-Autoevaluacion)](4.-Autoevaluacion)
- [[Conclusiones, Retos y Trabajo Futuro](https://claude.ai/chat/5.-Conclusiones)](5.-Conclusiones)
- [[Anexos](https://claude.ai/chat/6.-Anexos)](6.-Anexos)
- [[Uso de Inteligencia Artificial](https://claude.ai/chat/7.-Uso-de-IA)](7.-Uso-de-IA)

## Equipo de Trabajo

- Esteban Sequeda
- Santiago Pulido
- Santiago Escobar

El detalle de roles, actividades y contribuciones individuales se encuentra documentado en la sección de Anexos.

## Video Demostrativo

[Enlace al video demostrativo de la etapa de validación del prototipo funcional]

## Nota

Este challenge fue desarrollado como parte de la asignatura Internet de las Cosas (2026-2) de la Facultad de Ingeniería de la Universidad de La Sabana, cumpliendo con los requerimientos establecidos en el enunciado del reto.
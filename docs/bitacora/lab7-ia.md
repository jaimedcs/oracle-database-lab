He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E019


## Entrada 1 — Preparación del Laboratorio 7

- **Herramienta:** ChatGPT (OpenAI).
- **Prompt:** Explica cómo preparar el entorno del Laboratorio 7 de Oracle 26ai, instalar el kit oficial y verificar los requisitos antes de comenzar los casos prácticos.
- **Código recibido:** Comandos para instalar el kit, ejecutar `instalar.sh`, crear la copia `lab7-inicio` y preparar el banco con `caso --preparar`.
- **Dónde lo usé:** Parte A, preparación del entorno.
- **Propósito:** Organizar la instalación y verificar el funcionamiento de Oracle antes de realizar las pruebas.
- **Qué hace:** Los comandos comprueban el contenedor, instalan los scripts del profesor, realizan una copia de seguridad y crean el banco de pruebas T6.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T152757Z_00_preparar.txt

## Entrada 2 — Caso C01: Black Friday

- **Herramienta:** ChatGPT (OpenAI).
- **Prompt:** Ayúdame a ejecutar las seis fases del caso C01 de rendimiento en Oracle, interpretar las métricas de concurrencia y comprobar si reducir el número de sesiones mejora la latencia.
- **Código recibido:** Comandos `caso C01 provocar`, `caso C01 entender`, `caso C01 diagnosticar`, `caso C01 solucionar`, `caso C01 validar` y `caso C01 observar`.
- **Dónde lo usé:** Parte B, caso C01.
- **Propósito:** Seguir el procedimiento del profesor y comprobar los resultados de la optimización.
- **Qué hace:** Los scripts generan cargas con distinto número de sesiones, miden el rendimiento, diagnostican las esperas por CPU y verifican la mejora al limitar el pool a dos sesiones.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T153728Z_C01_validar.txt


## Entrada 3 — Caso C03: Hard parse y variables de enlace

- **Herramienta:** ChatGPT (OpenAI).
- **Prompt:** Ayúdame a ejecutar y analizar el caso C03 de Oracle, comparando consultas con literales, variables de enlace y CURSOR_SHARING=FORCE, e interpretando los hard parses y tiempos de ejecución.
- **Código recibido:** Comandos `caso C03 provocar`, `caso C03 entender`, `caso C03 diagnosticar`, `caso C03 solucionar`, `caso C03 validar` y `caso C03 observar`.
- **Dónde lo usé:** Parte C, caso C03.
- **Propósito:** Ejecutar correctamente los scripts del profesor y comprobar qué alternativa reduce el coste del análisis SQL.
- **Qué hace:** Los scripts ejecutan 5.000 consultas y comparan los análisis completos, el tiempo de respuesta y la reutilización de cursores. Con variables BIND se redujeron los hard parses de 5.075 a 28 y el tiempo de 4.430 a 260 ms.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154246Z_C03_validar.txt

## Entrada 4 — Caso C04: Optimización de ordenaciones

- **Herramienta:** ChatGPT (OpenAI).
- **Prompt:** Explícame cómo ejecutar el caso C04 de Oracle y analizar un informe que realiza ordenaciones en TEMP, identificando las restricciones de memoria y comprobando la mejora obtenida con un TOP-N.
- **Código recibido:** Comandos `caso C04 provocar`, `caso C04 entender`, `caso C04 diagnosticar`, `caso C04 solucionar`, `caso C04 validar` y `caso C04 observar`.
- **Dónde lo usé:** Parte C, caso C04.
- **Propósito:** Comprender el uso de memoria PGA y TEMP, localizar la configuración que perjudicaba al informe y comprobar la mejora.
- **Qué hace:** Los scripts generan un informe con ordenación, identifican el disparador que impone WORKAREA_SIZE_POLICY=MANUAL, aplican la solución y verifican el resultado. El tiempo bajó de 2.770 a 140 ms y las escrituras en TEMP de 5.456 bloques a cero.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154353Z_C04_validar.txt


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


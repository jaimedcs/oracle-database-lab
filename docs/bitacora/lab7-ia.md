He leído la política de uso de IA de la asignatura.

# Declaración de uso de IA · Lab 7 · E019


## Entrada 1 — Preparación del Laboratorio 7

- **Herramienta:** ChatGPT.
- **Prompt:** Explica cómo preparar el entorno del Laboratorio 7 de Oracle 26ai, instalar el kit oficial y verificar los requisitos antes de comenzar los casos prácticos.
- **Código recibido:** Comandos para instalar el kit, ejecutar `instalar.sh`, crear la copia `lab7-inicio` y preparar el banco con `caso --preparar`.
- **Dónde lo usé:** Parte A, preparación del entorno.
- **Propósito:** Organizar la instalación y verificar el funcionamiento de Oracle antes de realizar las pruebas.
- **Qué hace:** Los comandos comprueban el contenedor, instalan los scripts del profesor, realizan una copia de seguridad y crean el banco de pruebas T6.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T152757Z_00_preparar.txt

## Entrada 2 — Caso C01: Black Friday

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a ejecutar las seis fases del caso C01 de rendimiento en Oracle, interpretar las métricas de concurrencia y comprobar si reducir el número de sesiones mejora la latencia.
- **Código recibido:** Comandos `caso C01 provocar`, `caso C01 entender`, `caso C01 diagnosticar`, `caso C01 solucionar`, `caso C01 validar` y `caso C01 observar`.
- **Dónde lo usé:** Parte B, caso C01.
- **Propósito:** Seguir el procedimiento del profesor y comprobar los resultados de la optimización.
- **Qué hace:** Los scripts generan cargas con distinto número de sesiones, miden el rendimiento, diagnostican las esperas por CPU y verifican la mejora al limitar el pool a dos sesiones.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T153728Z_C01_validar.txt


## Entrada 3 — Caso C03: Hard parse y variables de enlace

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a ejecutar y analizar el caso C03 de Oracle, comparando consultas con literales, variables de enlace y CURSOR_SHARING=FORCE, e interpretando los hard parses y tiempos de ejecución.
- **Código recibido:** Comandos `caso C03 provocar`, `caso C03 entender`, `caso C03 diagnosticar`, `caso C03 solucionar`, `caso C03 validar` y `caso C03 observar`.
- **Dónde lo usé:** Parte C, caso C03.
- **Propósito:** Ejecutar correctamente los scripts del profesor y comprobar qué alternativa reduce el coste del análisis SQL.
- **Qué hace:** Los scripts ejecutan 5.000 consultas y comparan los análisis completos, el tiempo de respuesta y la reutilización de cursores. Con variables BIND se redujeron los hard parses de 5.075 a 28 y el tiempo de 4.430 a 260 ms.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154246Z_C03_validar.txt

## Entrada 4 — Caso C04: Optimización de ordenaciones

- **Herramienta:** ChatGPT.
- **Prompt:** Explícame cómo ejecutar el caso C04 de Oracle y analizar un informe que realiza ordenaciones en TEMP, identificando las restricciones de memoria y comprobando la mejora obtenida con un TOP-N.
- **Código recibido:** Comandos `caso C04 provocar`, `caso C04 entender`, `caso C04 diagnosticar`, `caso C04 solucionar`, `caso C04 validar` y `caso C04 observar`.
- **Dónde lo usé:** Parte C, caso C04.
- **Propósito:** Comprender el uso de memoria PGA y TEMP, localizar la configuración que perjudicaba al informe y comprobar la mejora.
- **Qué hace:** Los scripts generan un informe con ordenación, identifican el disparador que impone WORKAREA_SIZE_POLICY=MANUAL, aplican la solución y verifican el resultado. El tiempo bajó de 2.770 a 140 ms y las escrituras en TEMP de 5.456 bloques a cero.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154353Z_C04_validar.txt


## Entrada 5 — Caso C07: Plan de ejecución real

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a ejecutar y analizar el caso C07 de Oracle, comparando EXPLAIN PLAN con el plan real y comprobando cómo una conversión implícita afecta al uso de índices.
- **Código recibido:** Comandos `caso C07 provocar`, `caso C07 entender`, `caso C07 diagnosticar`, `caso C07 solucionar`, `caso C07 validar` y `caso C07 observar`.
- **Dónde lo usé:** Parte D, caso C07.
- **Propósito:** Identificar por qué una consulta no utilizaba el índice y verificar la mejora obtenida al corregir el tipo de dato.
- **Qué hace:** Los scripts comparan el plan previsto con el real, diagnostican la conversión implícita y verifican que la consulta optimizada utiliza el índice IX_T6_PED_CP. Las lecturas bajaron de 5227 a 95 y la latencia p95 de 98 a 9 ms.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154647Z_C07_validar.txt

## Entrada 6 — Caso C08: Estadísticas extendidas

- **Herramienta:** ChatGPT.
- **Prompt:** Explícame cómo ejecutar el caso C08 de Oracle, analizar las diferencias entre E-Rows y A-Rows y comprobar cómo las estadísticas extendidas mejoran la estimación de cardinalidad.
- **Código recibido:** Comandos `caso C08 provocar`, `caso C08 entender`, `caso C08 diagnosticar`, `caso C08 solucionar`, `caso C08 validar` y `caso C08 observar`.
- **Dónde lo usé:** Parte D, caso C08.
- **Propósito:** Comprender los errores de estimación del optimizador cuando existen columnas relacionadas.
- **Qué hace:** Los scripts muestran la estimación inicial de 3 clientes frente a 56 reales, crean estadísticas extendidas para CIUDAD y COMUNIDAD y verifican que la nueva estimación se aproxima a 50 clientes.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154705Z_C08_validar.txt


## Entrada 7 — Caso C12: Estadísticas obsoletas

- **Herramienta:** ChatGPT.
- **Prompt:** Explica cómo diagnosticar estadísticas desactualizadas en Oracle y comprobar la mejora del plan de ejecución después de actualizarlas.
- **Código recibido:** Comandos `caso C12 provocar`, `entender`, `diagnosticar`, `solucionar`, `validar` y `observar`, utilizando el kit del profesor.
- **Dónde lo usé:** Parte E, caso C12.
- **Propósito:** Identificar cómo afectan las estadísticas obsoletas al optimizador.
- **Qué hace:** Los scripts provocan un cambio en los datos, comparan las estadísticas con la realidad y comprueban el resultado de actualizarlas. Las lecturas bajaron de 212241 a 5925.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T154945Z_C12_validar.txt

## Entrada 8 — Caso C13: Estadísticas pendientes

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a comprender cómo probar y publicar estadísticas pendientes en Oracle y cómo restaurarlas o bloquearlas cuando sea necesario.
- **Código recibido:** Comandos `caso C13 provocar`, `entender`, `diagnosticar`, `solucionar`, `validar` y `observar`.
- **Dónde lo usé:** Parte E, caso C13.
- **Propósito:** Comprender cómo modificar estadísticas sin alterar los planes de todas las sesiones antes de comprobarlas.
- **Qué hace:** Los scripts preparan estadísticas pendientes, las prueban y publican. La validación confirma 185277 pedidos estimados y reales, histograma FREQUENCY y ninguna estadística pendiente.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T155025Z_C13_validar.txt

## Entrada 9 — Caso C14: Índice invisible

- **Herramienta:** ChatGPT.
- **Prompt:** Explica cómo probar un índice invisible en Oracle antes de hacerlo visible y cómo comprobar su impacto en las lecturas lógicas.
- **Código recibido:** Comandos `caso C14 provocar`, `entender`, `diagnosticar`, `solucionar`, `validar` y `observar`.
- **Dónde lo usé:** Parte E, caso C14.
- **Propósito:** Comprobar la mejora de una consulta utilizando un índice nuevo sin afectar inicialmente a otras sesiones.
- **Qué hace:** Los scripts crean y prueban un índice invisible, lo publican y miden su utilización. Las lecturas bajaron de 5265 a 118 y el índice quedó VISIBLE y VALID.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T155041Z_C14_validar.txt


## Entrada 10 — Caso C17: Diagnóstico de rendimiento

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a ejecutar y analizar el incidente INC-604, identificar la causa de la lentitud mediante AWR, ASH y ADDM, y comprobar la mejora. Explica también cómo recuperar una línea base histórica desde AWR.
- **Código recibido:** Comandos para ejecutar las seis fases de C17 y consultas SQL para recuperar desde AWR la línea base ANTES que faltaba.
- **Dónde lo usé:** Parte F, caso C17.
- **Propósito:** Diagnosticar el problema, contrastar las mediciones anteriores y posteriores y completar la validación del caso.
- **Qué hace:** Los scripts registran instantáneas AWR, analizan la actividad y el plan de ejecución y prueban la versión optimizada. La consulta adicional recuperó los datos históricos de la versión anterior desde AWR. La validación final confirmó cinco comprobaciones OK, con una latencia p95 de 0,41 ms frente a 131,4 ms.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T160559Z_C17_validar.txt

## Entrada 11 — Caso C18: SQL Plan Management

- **Herramienta:** ChatGPT.
- **Prompt:** Explícame cómo recuperar un plan de ejecución eficiente desde AWR mediante SQL Plan Management y comprobar que la aplicación utiliza la línea base aceptada.
- **Código recibido:** Comandos de las seis fases del caso C18 del kit del profesor.
- **Dónde lo usé:** Parte F, caso C18.
- **Propósito:** Comprender cómo proteger un plan de ejecución probado cuando cambian las estadísticas.
- **Qué hace:** Los scripts comparan los planes de ejecución anteriores y posteriores, recuperan desde AWR el plan eficiente, crean una línea base SPM y comprueban que Oracle la utiliza.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/casos/20261204T160916Z_C18_validar.txt


## Entrada 12 — Incidente INC-606: Índice invisible

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a diagnosticar una regresión de rendimiento en búsquedas por código postal en Oracle y a comprobar si el problema está relacionado con la visibilidad de un índice.
- **Código recibido:** Comandos `incidente INC-606 romper`, `pistas` y `verificar`, `t6 indices PEDIDO` y SQL `ALTER INDEX T6.IX_T6_PED_CP VISIBLE`.
- **Dónde lo usé:** Parte G, incidente INC-606.
- **Propósito:** Identificar la causa de la lentitud y aplicar una corrección sin reconstruir el índice.
- **Qué hace:** Consulta el estado de los índices y restaura la visibilidad del índice de código postal. Las lecturas por búsqueda bajaron de 5310 a 101.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/incidentes/20261204T161427Z_INC-606_verificar.txt

## Entrada 13 — Incidente INC-610: Parámetro del optimizador

- **Herramienta:** ChatGPT.
- **Prompt:** Explícame cómo detectar un parámetro del optimizador modificado en una PDB de Oracle y restaurar su valor por defecto sin dejar cambios persistentes en el SPFILE.
- **Código recibido:** Comandos para consultar V$SYSTEM_PARAMETER y SQL `ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH`.
- **Dónde lo usé:** Parte G, incidente INC-610.
- **Propósito:** Resolver un cambio generalizado de planes de ejecución causado por una configuración incorrecta.
- **Qué hace:** Comprueba que optimizer_index_cost_adj estaba en 2300 y elimina su modificación en FREEPDB1 para recuperar el valor por defecto 100. La verificación confirmó que el parámetro no permanecía guardado en el SPFILE y que la aplicación volvió a utilizar el índice.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/incidentes/20261204T161952Z_INC-610_verificar.txt

## Entrada 14 — Incidente INC-612: Índice basado en función

- **Herramienta:** ChatGPT.
- **Prompt:** Ayúdame a diagnosticar una búsqueda lenta mediante UPPER(email) en Oracle y a crear un índice basado en función para reducir las lecturas lógicas.
- **Código recibido:** Comandos de diagnóstico y SQL `CREATE INDEX t6.ix_t6_cli_upper_email ON t6.cliente (UPPER(email))`.
- **Dónde lo usé:** Parte G, incidente INC-612.
- **Propósito:** Conseguir que Oracle utilice un índice en la búsqueda de clientes por correo electrónico sin distinguir mayúsculas y minúsculas.
- **Qué hace:** Crea un índice basado en la expresión UPPER(email). La validación confirma que se utiliza el índice y que las lecturas bajaron de 1426 a 110.
- **Evidencia de ejecución:** docs/bitacora/lab7/evidencia/incidentes/20261204T162120Z_INC-612_verificar.txt



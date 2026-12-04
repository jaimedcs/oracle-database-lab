# Laboratorio 7 · Respuestas · E019

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->
## Parte B · C01 · Más sesiones no es más rendimiento
1. Con 1 sesión obtuve 4,1 llamadas/s y una p95 de 262,8 ms. Con 8 sesiones llegué a 8,1 llamadas/s, pero la p95 subió a 1.431,6 ms. Con 2 sesiones conseguí 8,3 llamadas/s y una p95 de 290 ms, por eso recomiendo un pool de 2: da prácticamente el mismo rendimiento que 8, pero sin tanta espera.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T153551Z_C01_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T153728Z_C01_validar.txt`.
2. La espera que más aparecía con 8 sesiones fue `resmgr:cpu quantum`, con un 70,4 % de las muestras. Significa que las sesiones estaban esperando turno de CPU: Oracle Free dispone de 2 CPU y tener 8 sesiones activas provoca cola, no ocho veces más trabajo.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T153552Z_C01_diagnosticar.txt`.
3. La ley de Little es N = X × R (con R en segundos). En mis mediciones salió aproximadamente N=1,0 con una sesión (4,1 × 0,2397), N=2,0 con dos (8,3 × 0,2369) y N=7,8 con ocho (8,1 × 0,9621). Cuadra con la concurrencia medida: cuando hay demasiadas sesiones aumenta sobre todo el tiempo de espera.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T153729Z_C01_observar.txt`.
## Parte C · C03 · Literales y análisis completos
1. Con 5.000 consultas utilizando literales medí 5.075 hard parses y 4.430 ms; con variables de enlace, 28 hard parses y 260 ms; y con `CURSOR_SHARING=FORCE`, también 28 hard parses, pero 410 ms. La mejor solución fue usar variables BIND desde la aplicación.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154245Z_C03_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154248Z_C03_observar.txt`.
2. `FORCE` sirve como parche porque Oracle sustituye literales por variables del sistema, pero no arregla el SQL de la aplicación y puede afectar a las estimaciones del optimizador. En `V$SQL`, muchas consultas con distintos literales comparten la misma firma normalizada (`FORCE_MATCHING_SIGNATURE`); en mi prueba Oracle llegó a mostrar `:"SYS_B_0"` en el texto normalizado. Lo definitivo es enviar sentencias parametrizadas.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T154248Z_C03_observar.txt`.
## Parte C · C04 · El informe que se desborda a TEMP
1. El informe original ordenaba 1.000.000 de filas, tardaba 2.770 ms y escribió 5.456 bloques en TEMP (unos 42,6 MB), con política `MANUAL`. Quitando el disparador heredado, el informe completo tardó 960 ms y no escribió TEMP; al pedir solo el TOP 100, tardó 140 ms, también con 0 bloques de TEMP. El disparador `T6.C04_LEGADO` imponía `WORKAREA_SIZE_POLICY=MANUAL` y `SORT_AREA_SIZE=1048576`.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154348Z_C04_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154352Z_C04_solucionar.txt`.
2. TOP 100 necesita mantener solo los mejores resultados, no ordenar toda la tabla completa. Por eso el `SORT ORDER BY STOPKEY` utiliza mucha menos memoria y se resuelve en modo `OPTIMAL`. La consulta completa hacía mucho más trabajo y con memoria manual tenía que escribir en disco.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154353Z_C04_validar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154354Z_C04_observar.txt`.
## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. El predicado que delataba el problema era la conversión implícita `TO_NUMBER("CODIGO_POSTAL")` sobre la columna indexada. La columna es `VARCHAR2`, pero la versión V1 de la aplicación mandaba el código postal como número. Al convertir la columna, Oracle no podía hacer la búsqueda normal con el índice.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154644Z_C07_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154648Z_C07_observar.txt`.
2. En la V1 se medían 5.227 lecturas y una p95 de 98 ms; en la V2, 95 lecturas y 9 ms. `EXPLAIN PLAN` no ejecuta la sentencia ni reproduce necesariamente el tipo real de los parámetros enlazados. El plan real de `DBMS_XPLAN.DISPLAY_CURSOR` sí enseñaba la conversión y el recorrido completo.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T154647Z_C07_validar.txt`.
## Parte D · C08 · E-Rows frente a A-Rows
1. Antes de crear la estadística extendida, el optimizador estimaba 3 clientes y salían 56. Después estimó 50, frente a los mismos 56 reales. El primer fallo aparecía en la línea de `TABLE ACCESS BY INDEX ROWID BATCHED` de `CLIENTE`, al combinar los filtros de ciudad y comunidad; los pasos posteriores heredaban esa estimación equivocada.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154702Z_C08_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154705Z_C08_validar.txt`.
2. Oracle multiplicaba las selectividades de `CIUDAD` y `COMUNIDAD` como si fueran independientes, pero una ciudad pertenece a una sola comunidad. Por eso calculaba unas 3 filas en vez de 56. El grupo de columnas `(CIUDAD, COMUNIDAD)` permite recoger la relación entre ambas y mejorar la estimación.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154701Z_C08_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154704Z_C08_solucionar.txt`.
## Parte E · C12 · Estadísticas obsoletas
1. Las estadísticas antiguas de `CARRITO` representaban 100 filas cuando realmente había 200.100. Eso provocó un plan con `NESTED LOOPS` y unas 212.241 lecturas lógicas. Después de recoger estadísticas de la tabla, el informe utilizó `HASH JOIN`, 5.925 lecturas y el indicador `STALE` quedó en `NO`.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T154941Z_C12_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T154945Z_C12_validar.txt`.
2. La tarea automática recoge estadísticas en ventanas de mantenimiento, no necesariamente justo después de una carga. Si se cargan los datos de madrugada, el informe de primera hora puede usar estadísticas antiguas. Lo adecuado es que el trabajo que realiza la carga recoja las estadísticas de `CARRITO` al terminar, antes de que la utilicen los informes.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T154946Z_C12_observar.txt`.
## Parte E · C13 · El ciclo de estadísticas con red
1. Primero puse la preferencia `PUBLISH=FALSE` y recogí estadísticas pendientes de `PEDIDO` con histograma para `ESTADO`. Comprobé las pendientes en `DBA_TAB_PENDING_STATS` y las probé solo en una sesión con `OPTIMIZER_USE_PENDING_STATISTICS=TRUE`; la estimación fue 185.277, igual a las filas reales. Después publiqué con `DBMS_STATS.PUBLISH_PENDING_STATS` y devolví `PUBLISH=TRUE`. El histograma se comprueba en `DBA_TAB_COL_STATISTICS`; el historial, en `DBA_TAB_STATS_HISTORY`, y el bloqueo, en `DBA_TAB_STATISTICS`.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T155023Z_C13_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T155025Z_C13_validar.txt`.
2. Al bloquear las estadísticas, la recogida produjo el error esperado `ORA-20005: object statistics are locked`. Es una protección intencionada, no que la tabla se haya estropeado. Si hace falta recoger de verdad, se pueden desbloquear con `DBMS_STATS.UNLOCK_TABLE_STATS` o utilizar `FORCE=>TRUE` de forma justificada; también probamos la restauración de estadísticas anteriores.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T155030Z_C13_observar.txt`.
## Parte E · C14 · El índice invisible
1. El panel pasó de 5.265 a 118 lecturas lógicas después de incorporar el índice compuesto `IX_T6_C14_PEND`. Primero lo creé como `INVISIBLE`, para que el resto de sesiones siguieran usando sus planes normales. Lo probé solamente en una sesión con `OPTIMIZER_USE_INVISIBLE_INDEXES=TRUE`, comprobé el nuevo plan y finalmente lo hice `VISIBLE`.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T155040Z_C14_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T155041Z_C14_validar.txt`.
2. El redo se genera tanto con el índice `INVISIBLE` como con el `VISIBLE`: invisibilidad no significa que el índice deje de mantenerse al insertar, modificar o borrar filas. Por eso hay que contar con su coste de escritura aunque solo estemos probando el acceso. La visibilidad cambia si el optimizador puede elegirlo, no el mantenimiento del índice.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T155049Z_C14_observar.txt`.
## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. El SLI era la latencia p95 de la búsqueda por código postal y el SLO era estar por debajo de 20 ms. Antes medí 131,4 ms y después 0,41 ms, cumpliendo el objetivo. La carga con 3 sesiones pasó de 3.244 a 35.299 búsquedas. El intervalo de AWR está delimitado por V1_INI=29, V1_FIN=30.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T155541Z_C17_entender.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T160559Z_C17_validar.txt`.
2. ASH permitió ver qué sesiones y esperas concentraban el problema; AWR identificó el SQL que consumía recursos en el intervalo y sus lecturas por ejecución; ADDM aportó el diagnóstico del periodo. Ninguna de ellas sustituía la revisión del plan real, que mostraba la causa. El único cambio aplicado fue utilizar la versión V2 de la búsqueda, pasando el código postal con el tipo correcto. Las lecturas bajaron de 5.253 a 98. Además, recuperé desde AWR la línea base `ANTES` porque faltaba en `T6.LINEA_BASE` y comprobé de nuevo los cinco OK.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T155545Z_C17_diagnosticar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T160559Z_C17_validar.txt`.
## Parte F · C18 · SQL Plan Management
1. En la comparación de mi ejecución aparecen estas mediciones: Lunes: el informe de pendientes con el histograma de ESTADO (y AWR guardando lo que pasa) ====================; Martes: el mismo informe ====================; CON_SPM plan 1767728868 206 lecturas/ejecución 9.7 ms línea base: SQL_PLAN_0a27u7nan424ba00b9863. El cambio de plan se comprobó comparando el mismo `SQL_ID` con distintos `PLAN_HASH_VALUE` y sus lecturas en AWR. La línea base SPM permitió recuperar el plan que usaba menos lecturas sin tener que modificar inmediatamente las estadísticas.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T160910Z_C18_provocar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T160915Z_C18_solucionar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T160916Z_C18_validar.txt`.
2. La evolución comparó el plan nuevo con el aceptado y no debía aceptar automáticamente uno peor. Con SPM se mantiene el plan probado y el candidato queda pendiente de evolución. Aun así, la causa original —las preferencias de recogida de estadísticas que habían dejado `ESTADO` sin histograma— sigue pendiente de corregirse en una ventana controlada para que no vuelva a suceder.
   Evidencia: `docs/bitacora/lab7/evidencia/casos/20261204T160918Z_C18_observar.txt`.
## Parte G · Incidente 1 · INC-606
- **Síntoma (con números):** la búsqueda por código postal estaba volviendo a ser lenta y realizaba 5.310 lecturas lógicas. El índice `IX_T6_PED_CP` existía y era `VALID`, pero estaba `INVISIBLE`.
- **Playbook y pasos seguidos (herramientas y vistas):** seguí PB-2 y RB-3. Ejecuté `incidente INC-606 pistas`, `incidente INC-606 verificar` y `t6 indices PEDIDO`, que mostró `VISIBILITY=INVISIBLE` en el índice.
- **Causa raíz:** se había ocultado el índice que necesitaba la versión V2 de la aplicación y Oracle recorría la tabla completa.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `ALTER INDEX T6.IX_T6_PED_CP VISIBLE;`. No reconstruí el índice porque estaba válido y el problema era únicamente su visibilidad.
- **Verificación (archivo de evidencia con todo OK):** 4 OK, la aplicación vuelve a utilizar el índice y las lecturas bajan de 5.310 a 101. Evidencia: `docs/bitacora/lab7/evidencia/incidentes/20261204T161427Z_INC-606_verificar.txt`.
- **Prevención:** revisar y documentar los cambios de visibilidad de índices y comprobar los planes de las consultas críticas después de cada cambio.
## Parte G · Incidente 2 · INC-610
- **Síntoma (con números):** varias consultas empezaron a cambiar de plan a la vez. En `FREEPDB1`, `optimizer_index_cost_adj` aparecía modificado con valor 2300, frente al valor normal 100.
- **Playbook y pasos seguidos (herramientas y vistas):** seguí PB-3 y RB-1. Leí el ticket, ejecuté `incidente INC-610 verificar` y consulté `V$SYSTEM_PARAMETER` para ver el valor y `ISMODIFIED`. La comprobación indicaba que el cambio también estaba guardado en el SPFILE de la PDB.
- **Causa raíz:** un parámetro de la PDB encarecía artificialmente los accesos por índice para el optimizador, afectando a muchos planes de ejecución.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** dentro de `FREEPDB1`, ejecuté `ALTER SYSTEM RESET optimizer_index_cost_adj SCOPE=BOTH;`. El RESET elimina el cambio tanto de memoria como de la configuración persistente, sin tocar el resto de parámetros.
- **Verificación (archivo de evidencia con todo OK):** 4 OK; el valor vuelve a 100, ya no queda guardado en el SPFILE y la búsqueda V2 usa de nuevo `IX_T6_PED_CP`. Evidencia: `docs/bitacora/lab7/evidencia/incidentes/20261204T161952Z_INC-610_verificar.txt`.
- **Prevención:** controlar y registrar cambios de parámetros por PDB, especialmente los del optimizador, y comparar planes después de mantenimiento o despliegues.
## Parte G · Incidente 3 · INC-612
- **Síntoma (con números):** la pantalla «¿Olvidaste tu contraseña?» tardaba y la búsqueda por correo realizaba 1.426 lecturas lógicas, recorriendo `T6.CLIENTE`.
- **Playbook y pasos seguidos (herramientas y vistas):** seguí PB-5 y RB-3. Consulté `incidente INC-612 pistas`, su verificación inicial y `t6 indices CLIENTE`; el problema aparecía al buscar por la expresión `UPPER(email)`.
- **Causa raíz:** el índice normal en `EMAIL` no permite aprovechar directamente el predicado sobre `UPPER(EMAIL)`, por lo que la búsqueda acababa recorriendo la tabla.
- **Arreglo aplicado (órdenes exactas) y por qué ese:** `CREATE INDEX t6.ix_t6_cli_upper_email ON t6.cliente (UPPER(email));`. Lo elegí porque coincide con la expresión que utiliza la consulta de recuperación de contraseña.
- **Verificación (archivo de evidencia con todo OK):** 4 OK; Oracle ya utiliza el índice basado en función y las lecturas bajaron de 1.426 a 110. Evidencia: `docs/bitacora/lab7/evidencia/incidentes/20261204T162120Z_INC-612_verificar.txt`.
- **Prevención:** revisar las funciones aplicadas a columnas filtradas antes de diseñar índices y controlar el uso real de los índices tras desplegar consultas nuevas.
## Parte H · Reflexión
1. De los cambios realizados, uno de los que me parece más útil por relación entre mejora y riesgo es el de C01. No hubo que modificar datos ni crear índices: solo ajustar el pool a 2 sesiones, que era la capacidad de CPU disponible. Con 8 sesiones se atendían 8,1 llamadas/s con p95 de 1.431,6 ms; con 2 se atendían 8,3 llamadas/s con p95 de 290 ms. También fue una buena lección C17, porque cambiar solamente la versión de la consulta bajó su p95 de 131,4 a 0,41 ms.
   Evidencias: `docs/bitacora/lab7/evidencia/casos/20261204T153728Z_C01_validar.txt`, `docs/bitacora/lab7/evidencia/casos/20261204T160559Z_C17_validar.txt`.
2. No he realizado un caso no evaluable adicional completo; esta pregunta es opcional. Como concepto relacionado, el incidente INC-612 me ayudó a entender el índice basado en `UPPER(email)`, que también se explica en C16.

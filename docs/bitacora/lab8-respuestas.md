# Laboratorio 8 · Respuestas · E019

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En mi prueba había tres transferencias esperando sobre la misma cuenta. El bloqueador era la sesión raíz marcada como INACTIVE en el árbol de bloqueos, con una transacción abierta que había dejado sin COMMIT. Las otras sesiones aparecían como ACTIVE, esperando en `enq: TX - row lock contention`, mientras la raíz seguía INACTIVE; el tiempo de inactividad se comprueba en `LAST_CALL_ET`.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165115Z_C01_diagnosticar.txt`.
2. Subir el aislamiento no libera el bloqueo y reiniciar la base sería una medida desproporcionada, porque deshace también otras transacciones. El bloqueo se resuelve cuando termina la transacción del bloqueador. Utilicé `KILL SESSION` para la sesión abandonada y `MAX_IDLE_BLOCKER_TIME=5` minutos como prevención; al validar no había esperas y el saldo quedó en 1015.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165120Z_C01_validar.txt`.


## Parte B · C02 · El interbloqueo (ORA-00060)
1. En el deadlock cada sesión poseía una fila bloqueada en modo exclusivo (X) y pedía la fila que tenía la otra: la transferencia 201→202 chocaba con la 202→201. Eso forma un ciclo de dos recursos TX y provoca `ORA-00060`. Las dos filas de mi grafo son: «TX-00050016-000002CC-CE1992F3-00000000 84 69 X 41282 90 61 X 25560» y «TX-00060009-000002F0-CE1992F3-00000000 90 61 X 25560 84 69 X 41282».
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165202Z_C02_diagnosticar.txt`.
2. Oracle deshace la sentencia elegida como víctima; no necesariamente toda la transacción. En este ejercicio, el manejador del procedimiento hizo después ROLLBACK de esa transferencia. La solución fue bloquear siempre las dos cuentas en el mismo orden por `ID_CUENTA` con `FOR UPDATE`; las dos transferencias terminaron y los saldos fueron 1010 y 990.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165209Z_C02_validar.txt`.


## Parte B · C03 · La clave ajena sin índice
1. El `DELETE` de una cuenta sin movimientos quedaba esperando en `enq: TX - row lock contention`, con petición compartida `S(4)` sobre la transacción de otro usuario. `ROW_WAIT_OBJ#` apuntaba a la tabla hija `MOVIMIENTO`, porque `MOVIMIENTO.ID_CUENTA` era una clave ajena sin índice. Aunque las sesiones no tocaban la misma fila, la comprobación de integridad obligaba a esperar.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165253Z_C03_diagnosticar.txt`.
2. Antes, la baja no terminaba hasta que se liberaba la transacción de la tabla hija; después de crear el índice, el borrado se completó prácticamente al instante. Usé `CREATE INDEX ... ONLINE` para permitir DML concurrente durante la construcción (aunque puede tener que esperar a transacciones ya abiertas). La validación muestra cero sesiones esperando.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165304Z_C03_validar.txt`.


## Parte B · C04 · La actualización perdida
1. El saldo inicial era 1000. Tres ingresos de 100 debían dejar 1300, pero sin protección quedaban 1100. La secuencia fue: sesión A lee 1000, B lee 1000, C lee 1000; las tres calculan 1100 y después escriben ese mismo valor. No aparece error, pero se pierden dos ingresos.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T165353Z_C04_entender.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T165354Z_C04_diagnosticar.txt`.
2. Con `SELECT ... FOR UPDATE`, cada sesión bloquea antes de leer: las otras esperan y ya leen el saldo actualizado; es seguro pero genera cola. `UPDATE ... SET saldo = saldo + 100` es más directo y atómico cuando no hace falta decidir usando una lectura previa. Con control optimista por versión se evita bloquear durante la lectura, pero hay que detectar conflictos y reintentar. En mi validación el saldo fue 1300 sin errores.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165400Z_C04_validar.txt`.


## Parte B · C09 · ORA-00054 y la cola de pagos
1. La sesión de cobros mantenía filas de `PAGO_PENDIENTE` bloqueadas, con la tabla en `ROW EXCLUSIVE` (`RX`, modo TM 3) y la sesión INACTIVE. El `ALTER TABLE` pedía un bloqueo incompatible; `DDL_LOCK_TIMEOUT` valía 0, así que devolvió inmediatamente `ORA-00054`. La sesión y `MODULE/ACTION` se identifican en `V$LOCKED_OBJECT` y `V$SESSION`.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165437Z_C09_diagnosticar.txt`.
2. El segundo cobrador utilizó `SKIP LOCKED` y tomó los pagos libres 3 a 6, saltando los pagos 1 y 2. El DDL, con `DDL_LOCK_TIMEOUT=60`, esperó aproximadamente cinco segundos a que terminara el cobro. `NOWAIT` falla al instante si la fila está ocupada; `WAIT n` espera hasta n segundos; `SKIP LOCKED` salta las filas ocupadas, por eso va bien para colas de trabajo.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T165446Z_C09_solucionar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T165447Z_C09_validar.txt`.


## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Al principio, el pago de 100 euros fallaba por la comisión de 2 euros: las cuentas 501, 502 y 503 seguían en 1000, 1000 y 0. Después de corregir `L8_PAGAR`, quedaron 900, 1100 y 0 y se anotó una comisión pendiente. `ROLLBACK TO SAVEPOINT` deshace solo lo realizado desde la marca, conservando el pago previo y dejando la transacción abierta hasta su COMMIT o ROLLBACK final.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T164955Z_C13_entender.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T165014Z_C13_validar.txt`.
2. S2 ya estaba esperando un bloqueo antes del `ROLLBACK TO` y pudo seguir esperando hasta que finalizara la transacción de S1; S3, al llegar después, sí podía adquirir la fila que se había liberado. El `UPDATE` mantenía un bloqueo TM de tipo `RX(3)`, incompatible con `SHARE NOWAIT`, que dio `ORA-00054`, pero compatible con `ROW SHARE`.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165011Z_C13_diagnosticar.txt`.


## Parte B · C14 · Lectura consistente del cuadre
1. Con `READ COMMITTED` las dos sumas del informe dieron una diferencia de 500 euros, porque cada sentencia ve su propia foto consistente y entre ambas se confirmó un ingreso de 500. Con `SERIALIZABLE` y con `READ ONLY`, la diferencia fue 0, porque la foto se mantiene durante toda la transacción.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T165534Z_C14_entender.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T165538Z_C14_diagnosticar.txt`.
2. El intento de UPDATE en una transacción `READ ONLY` provocó `ORA-01456`. Es adecuado para informes porque evita mezclar datos de momentos diferentes sin bloquear al escritor; el coste es que una lectura muy larga necesita conservar versiones antiguas en el undo y podría sufrir `ORA-01555`. Al validar el ingreso se confirmó, el informe cuadró y nadie quedó bloqueado.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165543Z_C14_validar.txt`.


## Parte C · C05 · ORA-01555
1. El problema empezó con un undo `UNDO_L8` de solo 10 MB, sin autoextensión y `UNDO_RETENTION=900` segundos. El informe falló tras unos 20 segundos con `ORA-01555` mientras otros procesos seguían modificando los datos. `V$UNDOSTAT.MAXQUERYLEN` registra consultas largas y `SSOLDERRCNT` cuenta los errores por versiones antiguas perdidas. Se amplió el espacio a 200 MB, se permitió crecer y se fijó retención de 1800 segundos.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T165727Z_C05_diagnosticar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T165754Z_C05_validar.txt`.
2. El que sufre `ORA-01555` es el lector: necesita una versión anterior para mantener su consulta consistente, pero el undo fue reutilizado por la actividad de los escritores. `RETENTION GUARANTEE` evita que se reutilice el undo necesario antes de tiempo, pero si el espacio se llena puede hacer fallar a los escritores con `ORA-30036`. Por eso hay que dimensionar a la vez espacio y retención.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T165755Z_C05_observar.txt`.


## Parte C · C06 · ORA-30036
1. La carga actualizaba 200000 filas en una sola transacción y requería aproximadamente 44.1 MB de undo. El primer intento falló porque `UNDO_L8` tenía 10 MB fijos y no podía ampliarse; Oracle devolvió `ORA-30036`. Tras ampliar y hacer autoextensible el undo, la sentencia terminó y no dejó modificaciones a medias.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T170230Z_C06_diagnosticar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T170236Z_C06_validar.txt`.
2. Si divido la carga en lotes con COMMIT, cada lote queda confirmado por separado y pierdo la atomicidad del conjunto: ante un fallo algunos datos ya estarán cambiados. Además, los COMMIT frecuentes pueden dificultar la lectura consistente de informes largos. Solo lo aceptaría si el proceso está diseñado para trabajar por lotes independientes, permite reanudar y dispone de controles de progreso.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T170241Z_C06_observar.txt`.


## Parte C · C12 · Recuperación de la instancia
1. Tras el `SHUTDOWN ABORT`, la cuenta 1 conservó 1111 porque el cambio estaba confirmado con COMMIT; la cuenta 2 volvió a 1000 porque el cambio a 2222 seguía pendiente. El alert log muestra la recuperación al arrancar: «10.1 DBA | 17:03:40 Started redo application at»; «10.1 DBA | 17:03:40 Completed redo application of 109.27MB»; «10.1 DBA | 17:03:41 Completed crash recovery at». Lo comprobé también consultando los saldos tras abrir la PDB.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T170344Z_C12_solucionar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T170346Z_C12_validar.txt`.
2. El roll forward aplica el redo para rehacer los cambios necesarios desde los ficheros de datos, incluso los que estaban pendientes; después Oracle utiliza undo para deshacer las transacciones no confirmadas. No hubo que restaurar una copia porque los ficheros seguían presentes: había fallado la instancia, no el almacenamiento. La recuperación de instancia se realizó al ejecutar `STARTUP`.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T170347Z_C12_observar.txt`.


## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. Antes del DELETE había 20 movimientos en la cuenta 77; tras borrarlos y confirmar quedaron 0. La marca anterior al borrado se registró en el SCN (el SCN registrado en la fase provocar) y utilicé `AS OF SCN` para recuperar las 20 filas. Habría podido recuperarlas mientras siguiera disponible el undo necesario para reconstruir esa versión, no necesariamente hasta una hora exacta garantizada.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T170412Z_C15_provocar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T170416Z_C15_solucionar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T170418Z_C15_validar.txt`.
2. Con FALSE se generó mucho más redo; con TRUE, el undo temporal pasó a TEMP y el redo se redujo claramente (las cifras exactas están en el diagnóstico). Al cambiar `UNDO_TABLESPACE`, el undo nuevo pasó a ONLINE y el anterior a OFFLINE, o PENDING OFFLINE mientras quedasen transacciones activas. Al terminar restablecí `UNDOTBS1` y se eliminó `UNDO_L8B`. `FLASHBACK QUERY` utiliza undo, mientras que `FLASHBACK DATABASE` utiliza flashback logs.
   Evidencias: `docs/bitacora/lab8/evidencia/casos/20261204T170415Z_C15_diagnosticar.txt`, `docs/bitacora/lab8/evidencia/casos/20261204T170418Z_C15_validar.txt`.


## Parte D · Incidente 1 · INC-801
- **Síntoma:** tres transferencias de +5 euros sobre la cuenta 119 no terminaban; el saldo seguía en 1000 en lugar de 1015, y había 3 sesiones esperando `enq: TX - row lock contention`.
- **Pasos del PB-8:** seguí el apartado A: ejecuté `incidente8 INC-801 pistas`, `incidente8 INC-801 verificar` y `t8 bloqueos`. El árbol identificó la raíz como SID 64, SERIAL# 24909, `INACTIVE`, módulo `INC-801`, acción `pantalla`, con tres sesiones esperando.
- **Causa raíz:** la pantalla dejó una transacción abierta sobre la cuenta 119 sin COMMIT ni ROLLBACK.
- **Arreglo y motivo:** `ALTER SYSTEM KILL SESSION '64,24909' IMMEDIATE;` para terminar solo la sesión abandonada y deshacer su operación. Después `ALTER SYSTEM SET MAX_IDLE_BLOCKER_TIME=5 SCOPE=BOTH;` para evitar bloqueadores inactivos prolongados.
- **Verificación:** 4 OK, 0 sesiones bloqueadas, saldo 1015 y prevención activa. Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261204T170621Z_INC-801_verificar.txt`.
- **Prevención y coste:** terminar las transacciones antes de que el usuario abandone la pantalla y vigilar las inactivas. El límite automático evita colas, pero puede interrumpir y deshacer trabajo abandonado que el usuario esperaba conservar.


## Parte D · Incidente 2 · INC-804
- **Síntoma:** el cierre contable fallaba con `ORA-01555` mientras los lotes acababan bien. El informe podía durar hasta 39 minutos (2340 s).
- **Pasos del PB-8:** seguí el apartado E: ejecuté `incidente8 INC-804 pistas`, `verificar`, `t8 undo` y `t8 parametros`. Observé `UNDO_L8` con 10 MB, sin autoextensión (`AUT=NO`), `UNDO_RETENTION=300` s y un contador `SSOLDERRCNT` de 1 en la franja consultada.
- **Causa raíz:** el undo era demasiado pequeño y la retención insuficiente para mantener la foto consistente de un informe largo.
- **Arreglo y motivo:** amplié el fichero de datos de `UNDO_L8` a `200M`, activé `AUTOEXTEND ON NEXT 20M MAXSIZE 1024M` y ejecuté `ALTER SYSTEM SET UNDO_RETENTION=3600 SCOPE=BOTH;`. Así se cubren los 2340 s del informe con margen y el tablespace puede crecer.
- **Verificación:** 4 OK; el informe leyó 200000 filas sin error, la retención fue de 3600 s y el undo quedó autoextensible. Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261204T170843Z_INC-804_verificar.txt`.
- **Prevención y coste:** controlar `V$UNDOSTAT`, consultas largas, espacio libre y crecimiento del undo. El coste es reservar más almacenamiento; con retención garantizada, el riesgo podría pasar del lector al escritor.


## Parte E · Reflexión
1. El caso que más se parece a una aplicación real es C01, porque una pantalla puede dejar una transacción abierta mientras alguien se va o pierde la conexión, y así bloquear a los demás. Ahora no dejaría un UPDATE pendiente mientras un usuario decide qué hacer: cerraría rápido la transacción y revisaría bloqueos con `t8 bloqueos`, `V$SESSION` y `V$LOCK`. INC-801 lo demostró con tres transferencias detenidas y después completadas al terminar la sesión abandonada.
   Evidencia: `docs/bitacora/lab8/evidencia/incidentes/20261204T170621Z_INC-801_verificar.txt`.
2. Esta pregunta es opcional: no he ejecutado un caso adicional de C07, C08, C10 o C11. De los evaluables, C15 me sirvió para entender la diferencia entre `ROLLBACK` y recuperar datos ya confirmados con `AS OF SCN` mientras existe el undo.
   Evidencia: `docs/bitacora/lab8/evidencia/casos/20261204T170418Z_C15_validar.txt`.

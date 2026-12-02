# Laboratorio 8 · Respuestas · E048

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab8-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab8/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab8/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · La sesión bloqueadora
1. En el árbol de `t8 bloqueos`, ¿quién bloqueaba, en qué estado (STATUS) y cuántos segundos llevaba así? ¿Cuántas sesiones esperaban y qué evento?

**Respuesta:** En el árbol de t8 bloqueos la raíz era la sesión 211,39736 (módulo L8-C01, acción pantalla-ana), con STATUS INACTIVE y el evento SQL*Net message from client, es decir, parada esperando al usuario. En el diagnóstico llevaba 75 s inactiva (LAST_CALL_ET) y su última sentencia fue UPDATE cuenta SET saldo = saldo - 10; en el árbol ya marcaba 126 s. Esperaban 3 sesiones (47, 48 y 222), las tres ACTIVE en enq: TX - row lock contention sobre CUENTA, todas con BLOCKING_SESSION = 211. En V$LOCK la 211 tenía el TX en X(6) con BLOCK = 1 y las otras lo pedían con REQUEST X(6). La fila era la cuenta 1 (Ana). Evidencia: C01_diagnosticar (20261202T180833Z).
2. ¿Por qué no se arregla subiendo el aislamiento ni reiniciando la base? ¿Qué hace MAX_IDLE_BLOCKER_TIME y qué valor pusiste?

**Respuesta:** Subir el aislamiento no sirve porque el bloqueo de fila TX en modo X dura hasta el final de la transacción de Ana y los escritores siempre esperan a otro escritor, sea cual sea el nivel; los lectores, además, no esperaban (el SELECT vio 1000). Reiniciar la base sería desproporcionado y no arregla la causa, que es una transacción abierta mientras el usuario piensa. Primero demostré que la 211 estaba abandonada (INACTIVE, 75 s) y la terminé con ALTER SYSTEM KILL SESSION '211,39736' IMMEDIATE, con SID y SERIAL# porque el SID se reutiliza; eso deshizo su UPDATE de -10 y las tres transferencias continuaron y confirmaron (saldo final 1015). MAX_IDLE_BLOCKER_TIME (minutos, 26ai) termina solo a un bloqueador inactivo que bloquea a otros durante más de ese tiempo, y puse 5 (0 = desactivado). Evidencia: C01_solucionar (20261202T180957Z) y C01_validar (20261202T181026Z).

## Parte B · C02 · El interbloqueo (ORA-00060)
1. Copia las dos filas del grafo (*deadlock graph*) y explica qué tenía y qué pedía cada sesión.
2. ¿Qué deshizo Oracle exactamente (la sentencia o la transacción)? ¿Por qué el orden fijo de bloqueo lo evita?

**Respuesta:** (1) El grafo del interbloqueo (evidencia C02_diagnosticar, 20261202T181331Z) tiene dos filas TX:

    TX-00090016-0000036C-CE1992F3-00000000   84   49  X  21138   85  211  X  28868
    TX-00060006-00000344-CE1992F3-00000000   85  211  X  28868   84   49  X  21138

En la primera fila la sesión 49 tiene el recurso (holds X) y la 211 lo espera (waits X). En la segunda es al revés: la 211 tiene el suyo y la 49 espera. Cada sesión tiene lo que la otra pide, así que forman un ciclo y ninguna puede avanzar. Oracle lo detectó, eligió como víctima a L1 (201->202) y le devolvió ORA-00060 a las 18:12:11. L2 terminó OK (C02_entender, 20261202T181245Z). (2) Oracle deshizo solo la sentencia de la víctima, el segundo UPDATE (línea 5 de L8_TRANSFERIR). La transacción de L1 seguía abierta y el ROLLBACK completo lo hizo el manejador del lote. Por eso los saldos quedaron en 201 = 1020 y 202 = 980, con suma 2000: se perdió una transferencia, no dinero. El orden fijo evita el interbloqueo porque este necesita que dos sesiones pidan los mismos recursos en orden contrario. El procedimiento corregido bloquea las dos filas con ORDER BY id_cuenta FOR UPDATE, así que todas empiezan por la cuenta de menor id. La segunda sesión espera sin tener nada que la otra necesite y no se forma ningún ciclo. En la validación hubo 0 ORA-00060, las 2 transferencias OK (18:14:28 y 18:14:30, la segunda esperó a la primera) y saldos 1010 y 990 (C02_validar, 20261202T181431Z; C02_observar, 20261202T181946Z).

## Parte B · C03 · La clave ajena sin índice
1. ¿Qué evento y qué petición (REQUEST) tenía el DELETE en 26ai, y sobre qué tabla apuntaba ROW_WAIT_OBJ#?
2. Tiempo del DELETE antes y después del índice. ¿Por qué creaste el índice ONLINE?

**Respuesta:** (1) El DELETE de la cuenta 10003 (sesión 56, action bajas) esperaba en el evento enq: TX - row lock contention, bloqueado por la sesión 222 (cafeteria, con un INSERT sin confirmar de la cuenta 55). En V$LOCK la 56 tenía su TX en X(6) y pedía además un TX con REQUEST = S(4) sobre la transacción de la 222. Su ROW_WAIT_OBJ# apuntaba a la tabla hija MOVIMIENTO, en la que el DELETE no toca ninguna fila (evidencia C03_diagnosticar, 20261202T182851Z). La causa es FK_MOV_CUENTA, la clave ajena de MOVIMIENTO(ID_CUENTA) hacia PK_CUENTA, que no tenía ningún índice que empezara por ID_CUENTA. (2) Antes del índice la baja llevaba 31 s esperando y seguía sin terminar (C03_entender, 20261202T182825Z). Después de crear IX_MOV_CUENTA, el mismo DELETE con el INSERT aún abierto tardó 00:00:00.01 y no quedó ninguna sesión esperando (C03_validar, 20261202T183030Z). Creé el índice con ONLINE porque así no impide los INSERT, UPDATE ni DELETE de producción mientras se construye (tardó 7,32 s, C03_solucionar, 20261202T182948Z); sin ONLINE habría bloqueado la tabla MOVIMIENTO durante ese tiempo. Para no tener que esperar a las transacciones abiertas, el kit terminó antes las dos sesiones.

## Parte B · C04 · La actualización perdida
1. Saldo esperado y saldo obtenido. Dibuja (en texto) la secuencia de lecturas y escrituras que pierde el ingreso.
2. Compara SELECT ... FOR UPDATE, UPDATE atómico y control optimista con versión: qué ganas y qué pierdes con cada uno.

**Respuesta:** (1) El saldo esperado de la cuenta 400 era 1300 (1000 + 3 ingresos de 100) y el obtenido fue 1200 (C04_entender, 20261202T183552Z). Nadie esperó a nadie y no hubo ningún error (0 sesiones en enq: TX, C04_diagnosticar, 20261202T183618Z). La secuencia, con los tiempos de mi salida, fue esta:

    1,1 s  I1 lee saldo = 1000
    1,8 s  I2 lee saldo = 1000 (I1 aún no ha confirmado)
    2,2 s  I1 escribe 1000 + 100 = 1100 y confirma
    2,7 s  I3 lee saldo = 1100
    2,8 s  I2 escribe 1000 + 100 = 1100 y confirma: pisa el ingreso de I1
    3,7 s  I3 escribe 1100 + 100 = 1200 y confirma

El procedimiento lee con un SELECT sin FOR UPDATE, espera 1 s y escribe un valor absoluto (v_saldo + p_importe), así que I2 escribió sobre una lectura ya vieja. READ COMMITTED garantiza que cada sentencia es correcta, no que la secuencia leer-calcular-escribir lo sea. (2) Con SELECT ... FOR UPDATE se gana un valor leído y vigente, con el que se puede decidir (aquí, la comprobación antifraude), y se pierde concurrencia: los ingresos se serializan, y los tres tardaron 6 s (C04_validar, 20261202T183719Z). Además, bloquear varias filas obliga a hacerlo siempre en el mismo orden, como en C02. Con UPDATE atómico (SET saldo = saldo + x) se gana sencillez y rapidez, porque no hay lectura previa y la fila solo se bloquea durante el UPDATE, pero solo vale si no hay que decidir con el valor leído. Con control optimista (columna VERSION y WHERE version = :v_leida) no se bloquea mientras se piensa y escala bien, pero hay que reintentar cuando el UPDATE afecta a 0 filas, y se necesita una columna más. En los tres casos se evita el ingreso perdido, y la corrección tiene un precio: esperar o reintentar.

## Parte B · C09 · ORA-00054 y la cola de pagos
1. ¿Qué sesión, MODULE/ACTION y modo (LOCKED_MODE) tenía la tabla cuando falló el ALTER TABLE? ¿Cuánto valía DDL_LOCK_TIMEOUT?
2. ¿Qué filas cogió el segundo cobrador con SKIP LOCKED y cuántos segundos esperó el ALTER TABLE con DDL_LOCK_TIMEOUT = 60? ¿Qué diferencia hay entre NOWAIT, WAIT n y SKIP LOCKED?

**Respuesta:** (1) Cuando falló el ALTER TABLE, la tabla PAGO_PENDIENTE la tenía la sesión 56, con MODULE L8-C09 y ACTION cobros, en modo RX(3) (LOCKED_MODE 3). Estaba INACTIVE desde hacía 86 s: una transacción abierta que había reservado los pagos 1 y 2 con SELECT ... FOR UPDATE y no había terminado (C09_diagnosticar, 20261202T184020Z). DDL_LOCK_TIMEOUT valía 0, el valor por defecto, así que el DDL no esperó y falló en unos 0,1 s con ORA-00054 sobre el bloqueo TM de la tabla (objeto 74576). El trabajador con NOWAIT también falló, con ORA-00054 y ORA-40097 y la transacción 2.16.981 como bloqueadora (C09_entender, 20261202T183957Z). (2) Con SKIP LOCKED, el segundo cobrador se saltó los pagos 1 y 2, que tenía reservados el primero, y cogió los pagos 3, 4, 5 y 6 (4 filas) sin esperar ni fallar (C09_solucionar, 20261202T184049Z). Con DDL_LOCK_TIMEOUT = 60, el ALTER TABLE esperó 6,11 s hasta que se cerró la sesión de cobros, y después terminó con Table altered; la columna ESTADO quedó en VARCHAR2(12) y no quedó ninguna sesión con la tabla bloqueada (C09_validar, 20261202T184117Z). La diferencia entre las tres opciones es cuánto se espera. NOWAIT no espera nada y falla al instante con ORA-00054. WAIT n espera hasta n segundos y falla si no consigue el bloqueo. SKIP LOCKED no espera ni falla, porque se salta las filas bloqueadas y devuelve solo las libres, lo que sirve para que varios trabajadores saquen filas de una misma cola. NOWAIT, WAIT n y SKIP LOCKED son cláusulas de SELECT ... FOR UPDATE. Para un DDL, el equivalente es DDL_LOCK_TIMEOUT, en segundos, a nivel de sesión o de sistema.

## Parte B · C13 · SAVEPOINT y LOCK TABLE
1. Saldos de 501, 502 y 503 antes y después del arreglo. ¿Qué deshace ROLLBACK TO SAVEPOINT, qué deja y por qué la transacción sigue abierta?

**Respuesta:** Antes del arreglo, tras el fallo de la comisión, los saldos eran 501 = 1000, 502 = 1000 y 503 = 0 porque el ROLLBACK total del manejador se llevó también el pago (evidencia C13_entender, 20261202T180051Z). Después del arreglo quedaron 501 = 900, 502 = 1100 y 503 = 0, con 1 comisión pendiente de 2 en PAGO_PENDIENTE (estado COMISION), según C13_validar (20261202T180501Z). ROLLBACK TO SAVEPOINT deshace solo lo posterior al savepoint (en el diagnóstico, el UPDATE de la 502 volvió a 1000 mientras la 501 se quedó en 900) y conserva lo anterior. La transacción sigue abierta porque DBMS_TRANSACTION.LOCAL_TRANSACTION_ID devolvió 7.25.774 y no (ninguna): solo termina con COMMIT o ROLLBACK (evidencia C13_diagnosticar, 20261202T180317Z).
2. ¿Por qué S2, que ya esperaba la fila 502, siguió esperando tras el ROLLBACK TO, y S3 sí la obtuvo? ¿Qué modo TM tenía la tabla y por qué SHARE NOWAIT dio ORA-00054 y ROW SHARE no?

**Respuesta:** S2 (SID 234) pidió la fila 502 mientras la tenía S1 (SID 211), y quedó encolada esperando a la transacción de S1. Tras el ROLLBACK TO, V$SESSION seguía mostrando a la 234 en enq: TX - row lock contention con bloqueador 211, porque la transacción de S1 seguía viva: el ROLLBACK TO soltó el bloqueo de la fila, pero quien ya esperaba no se despierta hasta que la transacción termina. S3, una sesión nueva, cogió la 502 al instante con FOR UPDATE NOWAIT porque el bloqueo ya estaba liberado. El UPDATE dejó la tabla CUENTA en modo RX(3) en V$LOCK (SID 234). LOCK TABLE ... SHARE MODE NOWAIT pide S(4), que choca con RX, y dio ORA-00054; ROW SHARE es RS(2), que convive con RX, y devolvió Table(s) Locked (evidencia C13_diagnosticar, 20261202T180317Z).

## Parte B · C14 · Lectura consistente del cuadre
1. DIFERENCIA con READ COMMITTED, con SERIALIZABLE y con READ ONLY. ¿Por qué cambia, si cada consulta es consistente por sí sola?
2. ¿Qué error dio el UPDATE dentro de READ ONLY? ¿Qué precio tiene alargar una transacción de solo lectura (piensa en el undo y en ORA-01555)?

**Respuesta:** (1) Con READ COMMITTED la DIFERENCIA fue 500 (C14_entender, 20261202T184321Z). Con SERIALIZABLE fue 0 (C14_diagnosticar, 20261202T184346Z), y con READ ONLY fue 0 también (C14_validar, 20261202T184434Z). En los tres casos se confirmó el mismo ingreso de 500 € en la cuenta 1 entre las dos sumas del informe (la cuenta 1 acabó en 1500). Cambia porque READ COMMITTED solo garantiza la consistencia de cada sentencia: cada SELECT ve lo confirmado en el instante en que empieza. La segunda suma empezó después del COMMIT del ingreso y lo vio, de modo que el informe mezcló dos fotos distintas, aunque cada suma fuera correcta por sí sola. SERIALIZABLE y READ ONLY dan consistencia de transacción: toda la transacción ve la foto del primer SELECT, y el ingreso confirmado después no entra. (2) El UPDATE dentro de READ ONLY dio ORA-01456 (may not perform insert, delete, update operation inside a READ ONLY transaction), en C14_diagnosticar. Alargar una transacción de solo lectura tiene un precio: para reconstruir la foto antigua, Oracle necesita el undo de todos los cambios hechos desde que empezó. UNDO_RETENTION vale 900 s en UNDOTBS1, pero es un objetivo, no una garantía. Si el informe dura más de lo que el undo conserva, o si el espacio de undo se reutiliza, falla con ORA-01555 (snapshot too old), como en C05. Por eso el informe debe ser corto, abrirse con SET TRANSACTION READ ONLY (que debe ser la primera sentencia de la transacción) y cerrarse con COMMIT. A cambio, no bloquea a nadie: C14_validar mostró 0 sesiones esperando.

## Parte C · C05 · ORA-01555
1. Tamaño del undo, AUTOEXTENSIBLE, UNDO_RETENTION y a qué segundo falló el informe. ¿Qué dicen MAXQUERYLEN y SSOLDERRCNT de V$UNDOSTAT?
2. ¿Quién sufre el error y quién lo provoca? ¿Por qué RETENTION GUARANTEE no es gratis?

**Respuesta:** (1) El undo era UNDO_L8, de 10 MB y no autoextensible (AUTOEXTENSIBLE = NO), con UNDO_RETENTION = 900 s (C05_provocar, 20261202T184708Z). El informe falló a los 43,9 s de la prueba (41,87 s de Elapsed) con ORA-01555 sobre el segmento _SYSSMU20_1744394904$, tras leer solo 1 fila (C05_entender, 20261202T185053Z). En V$UNDOSTAT, SSOLDERRCNT valió 1 en la franja 18:44-18:51, que es el error de ese informe. En la misma franja, los lotes generaron 6315 bloques de undo y la retención ajustada bajó de 900 s a 54 s, mientras que NOSPACEERRCNT se quedó en 0 (C05_diagnosticar, 20261202T185135Z). MAXQUERYLEN salió 0 en todas mis franjas, así que no me aportó nada. Las pruebas útiles fueron SSOLDERRCNT, la retención ajustada y el alert log, que registró el ORA-01555 a las 18:50:53. (2) Sufre el error el lector, es decir, el informe de cierre: su foto consistente, la del SCN de apertura del cursor, necesitaba el undo de los lotes, y ese undo ya se había reutilizado. Lo provoca la combinación de los lotes (200 UPDATE de 1000 filas, cada uno con su COMMIT, que libera el undo para reutilizarlo) y de un undo pequeño y fijo: los 9 MB ocupados estaban UNEXPIRED, sin nada EXPIRED que reutilizar, y Oracle prefirió no frenar a los escritores. UNDO_RETENTION es un objetivo, no una garantía. RETENTION GUARANTEE sí obliga a Oracle a no sobrescribir undo no expirado, pero no es gratis: si el undo se llena, el error pasa del lector a los que escriben, que reciben ORA-30036 (C06). La corrección real fue dar espacio (200 MB, autoextensible hasta 2 GB) y subir UNDO_RETENTION a 1800 s, tras lo cual el informe leyó las 200000 filas en 23 s (C05_solucionar, 20261202T185228Z; C05_validar, 20261202T185347Z).

## Parte C · C06 · ORA-30036
1. Bloques y MB de undo que necesitaba la carga (USED_UBLK) y tamaño del undo cuando falló.
2. ¿Qué pasaría con la atomicidad si partieras la carga en lotes con COMMIT? ¿Cuándo lo aceptarías?

**Respuesta:** (1) La carga, un UPDATE de 200000 filas en una sola transacción, necesitó 5651 bloques de undo, es decir, 44,1 MB (USED_UBLK de C06_validar, 20261202T190956Z). El undo, UNDO_L8, medía 10 MB y no era autoextensible, así que no cabía: el UPDATE falló a los 12,38 s con ORA-30036 (unable to extend segment by 8 in undo tablespace 'UNDO_L8') y se deshizo entero (C06_entender, 20261202T190725Z). V$UNDOSTAT lo contó en NOSPACEERRCNT = 1, con SSOLDERRCNT = 0 (C06_diagnosticar, 20261202T190855Z). El tablespace era NOGUARANTEE, así que la garantía de retención no tuvo nada que ver: el undo de una transacción en curso es ACTIVE y no se puede reutilizar. Lo resolví con 200 MB y AUTOEXTEND hasta 2 GB, y la misma carga terminó en 5,3 s (C06_solucionar, 20261202T190930Z). (2) Con COMMIT por lotes, la carga deja de ser atómica: si falla a mitad, los lotes ya confirmados se quedan aplicados y los demás no, y hay que poder saber por dónde reanudar. Además no es una cura gratis: libera antes el undo, pero eso traslada el problema a los lectores, que pueden recibir ORA-01555, como pasó en C05. Lo aceptaría cuando la carga fuera repetible o reanudable (por ejemplo, con una marca de progreso o filas ya marcadas como procesadas) y cuando un estado parcial fuera tolerable, como en una migración o un archivado. No lo aceptaría en una operación contable que deba aplicarse entera o no aplicarse. La regla de fondo es que la transacción más grande marca el tamaño mínimo del undo, y que hay que medirla (V$TRANSACTION.USED_UBLK) y dimensionar con margen.

## Parte C · C12 · Recuperación de la instancia
1. ¿Qué valores tenían las cuentas 1 y 2 tras la caída y por qué una sobrevive y la otra no? Copia las líneas del alert log que lo prueban.
2. ¿Qué parte hace el roll forward (redo) y qué parte el rollback (undo)? ¿Por qué no hubo que restaurar nada?

**Respuesta:** (1) Tras la caída, la cuenta 1 valía 1111 y la cuenta 2 valía 1000 (C12_validar, 20261202T191449Z). La cuenta 1 se confirmó con COMMIT antes del SHUTDOWN ABORT: en el COMMIT, LGWR escribió su redo en los ficheros de redo en línea, así que pudo reaplicarse al abrir (durabilidad). La cuenta 2 se puso a 2222 pero nunca se confirmó, de modo que la recuperación la deshizo con el undo y volvió a su saldo original (atomicidad). Líneas del alert log (C12_solucionar, 20261202T191340Z): «Crash Recovery excluding pdb 2 which was cleanly closed.», «Started redo application at», «Completed redo application of 101.40MB» y «Completed crash recovery at» (19:13:20 a 19:13:26). El apagado se ve en C12_diagnosticar (20261202T191253Z): «Shutting down Oracle instance (abort)» e «Instance terminated by USER». (2) El roll forward usa el redo: rehace todos los cambios posteriores al último checkpoint, también los no confirmados (aquí 101,40 MB), y deja los ficheros de datos en un estado consistente. El rollback usa el undo: deshace los cambios de las transacciones sin confirmar, como el 2222 de la cuenta 2. La base se abre antes de terminar este segundo paso, y lo completan SMON y las sesiones que tropiezan con esas filas. No hubo que restaurar nada porque la recuperación de la instancia es automática y solo necesita los redo en línea y el undo, que sobrevivieron; no usa copias de seguridad ni archivelogs. Restaurar solo haría falta si se perdieran ficheros (recuperación del medio). El tiempo lo acota FAST_START_MTTR_TARGET, que aquí vale 0 (desactivado), con un MTTR estimado de 17 s (C12_observar, 20261202T191509Z).

## Parte C · C15 · Flashback, undo temporal y cambio de undo
1. SCN anotado, filas de la cuenta 77 antes del borrado, después y recuperadas con AS OF SCN. ¿Hasta cuándo habrías podido recuperarlas?
2. Redo generado por la carga en la tabla temporal con TEMP_UNDO_ENABLED = FALSE y = TRUE. Al cambiar UNDO_TABLESPACE, ¿qué estado tenían los segmentos del undo antiguo y del nuevo?

**Respuesta:** (1) El SCN anotado antes del borrado fue 12626121. La cuenta 77 tenía 20 movimientos antes del DELETE, 0 después (C15_entender, 20261202T191638Z) y 20 al leerla con AS OF SCN 12626121 (C15_diagnosticar, 20261202T191707Z). Recuperé las filas con INSERT ... SELECT ... AS OF SCN y volvieron a quedar 20 movimientos (C15_solucionar, 20261202T191735Z). Podría haberlas recuperado mientras el undo conservara esas versiones: undo_retention valía 900 s (15 min), y como UNDOTBS1 es NOGUARANTEE, Oracle podía reutilizar ese undo antes si necesitaba el espacio, y entonces habría salido ORA-01555. (2) Con TEMP_UNDO_ENABLED = FALSE, el INSERT de 20000 filas en la tabla temporal generó 124708 bytes de redo, y con TRUE solo 280 bytes, unas 445 veces menos, porque su undo va a TEMP y no se protege con redo. Al cambiar UNDO_TABLESPACE a UNDO_L8B, sus 10 segmentos quedaron ONLINE y los 10 de UNDOTBS1 quedaron OFFLINE. No vi PENDING OFFLINE porque UNDOTBS1 no tenía transacciones activas en ese momento. Si las hubiera tenido, habría quedado PENDING OFFLINE hasta que terminaran.

## Parte D · Incidente 1 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte D · Incidente 2 · INC-8NN
- **Síntoma (con números):**
- **Pasos del PB-8 seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita) y qué precio aceptas:**

## Parte E · Reflexión
1. De los once casos ★, ¿cuál se parece más a algo que hayas visto en una aplicación real o en tus prácticas? ¿Qué harías distinto ahora?
2. Un caso sin ★ (C07, C08, C10 o C11) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

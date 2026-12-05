# Laboratorio 7 · Respuestas · E036

<!--
CÓMO SE RELLENA
- Copia este archivo como docs/bitacora/lab7-respuestas.md y pon tu código en el título.
- Responde con TUS números: cada respuesta cita el archivo de evidencia de donde sale (docs/bitacora/lab7/evidencia/...).
  Una cifra sin evidencia no puntúa. Las cifras del PPTX son de referencia: las tuyas serán parecidas, no iguales.
- 3 a 6 líneas por pregunta. No pegues salidas enteras: el archivo de evidencia ya las tiene.
- No borres los títulos: scripts/lab7/09-verificacion-final.sh comprueba que están todos.
-->

## Parte B · C01 · Más sesiones no es más rendimiento
1. ¿Cuántas llamadas por segundo y qué p95 tuviste con 1, 2 y 8 sesiones? ¿Qué número de sesiones recomiendas y por qué?
	1 sesion:	7,5 l/s		138,5 ms
	2 sesiones:	13,9 l/s	155 ms
	8 sesiones:	12,4 l/s	1052,5 ms
	2 sesiones, con 2 sesiones se obtiene el máximo throughput, con una latencia cercana a la de una sola sesion.

	20261125T174527Z_C01_entender.txt
	20261125T175752Z_C01_validar.txt

2. ¿Qué evento domina con 8 sesiones y qué significa en Oracle Free?
	resmgr:cpu quantum, 235 muestras.
	Es la espera que pone el Resource Manager de Oracle Free cuando una sesion quiere CPU pero la instancia ya esta usando todo lo que tiene permitido, esta limitada a 2 hilos.

	20261125T175106Z_C01_diagnosticar.txt

3. Comprueba la ley de Little (N = X · R) con tus tres medidas.
	N	X	R
	1	7,5	0,133
	2	13,9	0,143
	8	12,4	0,645

	20261125T175802Z_C01_observar.txt

## Parte C · C03 · Literales y análisis completos
1. Análisis completos y tiempo con literales, con variables de enlace y con CURSOR_SHARING = FORCE (tus cifras).
				Hard Passes	Tiempo total	ms/ficha
	literales		5069		2780 ms		0,548
	variables de enlace	28		160 ms		5,714
	CURSOR_SHARING		29		130 ms		4,482

	20261125T182952Z_C03_observar.txt
	20261125T182736Z_C03_diagnosticar.txt

2. ¿Por qué FORCE es un puente y no la solución? ¿Qué ve el DBA en V$SQL que lo delata (FORCE_MATCHING_SIGNATURE)?
	Reemplaza todos los literales del ambito donde se activa, incluidos los que el optimizador necesita para estimar bien.

	20261125T182736Z_C03_diagnosticar.txt

## Parte C · C04 · El informe que se desborda a TEMP
1. Bloques de TEMP, tipo de pasada y tiempo del informe antes y después. ¿Qué hacía el disparador de logon?
	El disparador es un AFTER LOGON ON t6_inf.SCHEMA, cada vez que la cuenta de informes iniciaba sesion, ejecutaba 2 sentencias. workarea_size_policy = MANUAL, sort_area_size = 1048576

	20261126T205757Z_C04_entender.txt
	20261126T205810Z_C04_diagnosticar.txt
	20261126T205851Z_C04_validar.txt

2. ¿Por qué el TOP 100 cabe en memoria y el informe completo no?
	En el TOP 100 lo da con SORT ORDER BY STOPKEY, se lee todas las lineas pero solo se guandan las 100 mejores y descarta el resto
	En el informe completo es con SORT ORDER BY, por lo que lee todas las filas y luego las muestra ordenadas, por lo que se cargan en memoria todas las filas

	20261126T205900Z_C04_observar.txt

## Parte D · C07 · EXPLAIN PLAN frente al plan real
1. Copia el predicado que delata el problema en el plan real y explica de dónde sale.
	"2 - filter(TO_NUMBER("CODIGO_POSTAL")=:B1)" CODIGO POSTAL es un texto, pero se manda como un numero, cuando compara un numero y un texto

	20261126T211134Z_C07_diagnosticar.txt

2. Lecturas y p95 de V1 y V2. ¿Por qué EXPLAIN PLAN no lo vio?
	No lo vio porque no analizo el mismo texto

	20261126T211134Z_C07_diagnosticar.txt
	20261126T211111Z_C07_entender.txt
	20261126T211311Z_C07_validar.txt

## Parte D · C08 · E-Rows frente a A-Rows
1. Estimación y filas reales antes y después del grupo de columnas. ¿En qué línea del plan se separan por primera vez?

	20261126T211931Z_C08_diagnosticar.txt
	20261126T212205Z_C08_validar.txt

2. ¿Por qué el optimizador multiplicaba mal las dos selectividades?
	El optimizador ve las columnas por separado, 100000*1/2000*1/18 = 3, pero cada ciudad pertenece a una sla comunidad, por lo que no es correcto

	20261126T212205Z_C08_validar.txt

## Parte E · C12 · Estadísticas obsoletas
1. Filas según las estadísticas y reales; método de unión y lecturas antes y después.
	Antes se unia con NESTED LOOPS con 200100 accesos
	Despues de solucionarlo se hace con un HASH JOIN con 5907 lecturas

	20261130T152901Z_C12_entender.txt
	20261130T152852Z_C12_provocar.txt
	20261130T152934Z_C12_diagnosticar.txt
	20261130T153334Z_C12_validar.txt

2. ¿Por qué la tarea automática no lo habría arreglado a tiempo? ¿Quién debe recoger y cuándo?
	Porque solo se ejecuta cuando esta en mantenimiento, de 22 a 2, la carga nocturna acaba despues de esas horas
	Deberia recogerlo el proceso de carga al acabar, con el GATHER TABLE STATS

	20261130T153347Z_C12_observar.txt

## Parte E · C13 · El ciclo de estadísticas con red
1. Describe el ciclo que seguiste (pendientes, probar, publicar, restaurar, bloquear) con la vista que comprueba cada paso.
	Pendientes	DBA_TAB_PENDING_STATS contra DBA_TAB_STATISTICS
	Probar		PLAN_TABLE.CARDINALITY
	Publicar	DBA_TAB_STATISTICS y DBA_TAB_COL_STATISTICS
	Restaurar	DBA_TAB_STATISTICS
	Bloquear	DBA_TAB_STATISTICS.STATTYPE_LOCKED

	20261130T154440Z_C13_solucionar.txt
	20261130T154633Z_C13_observar.txt

2. ¿Qué error obtuviste al recoger sobre estadísticas bloqueadas y cómo se recoge si de verdad hace falta?
	ORA-20005 (Object statistics are locked)

	20261130T154633Z_C13_observar.txt

## Parte E · C14 · El índice invisible
1. Lecturas por apertura del panel antes y después. ¿Cómo probaste el índice sin que lo viera nadie más?
	5260 lecturas antes, y 118 lecturas despues.
	Creando el indice INVISIBLE ONLINE, activar optimizer_user_invisible_indexes TRUE en mi sesion solamente y lanzando la consulta

	20261205T170540Z_C14_entender.txt
	20261205T170859Z_C14_validar.txt
	20261205T170826Z_C14_solucionar.txt

2. Redo con el índice INVISIBLE y VISIBLE: ¿qué demuestra?
	INVISIBLE oculta el indice al optimizador, el DML lo ve igual

	20261205T170958Z_C14_observar.txt

## Parte F · C17 · INC-604 con AWR, ASH y ADDM
1. SLI y SLO; p95 antes y después; instantáneas AWR que usaste.
		Antes	Despues
	p95	364,6ms	0,58ms

	Instantaneas AWR V1 50 y 51

	20261205T173116Z_C17_entender.txt
	20261205T173733Z_C17_validar.txt

2. ¿Qué dijeron ASH, AWR y ADDM, y qué no podían decirte? ¿Cuál fue el ÚNICO cambio?
	ASH muestra la accion C17_V1 y el proceso 0dbx... ocupando casi toda la CPU. No dice porque consumia tanta CPU
	AWD muestra que SQL paso entre los 2 intervalos. Pero no muestar el motivo del escaneo
	ADDM dice que parte del DB time es ese SQL. Pero no dice la causa real de porque gasta tanto tiempo

	20261205T173200Z_C17_diagnosticar.txt
	20261205T173235Z_C17_solucionar.txt

## Parte F · C18 · SQL Plan Management
1. PLAN_HASH_VALUE y lecturas del lunes, del martes y con la línea base.
		PLAN_HASH_VALUE	Lecturas
	Lunes	1767728868	195
	Martes	2571571058	5227
	L Base	1767728868	192

	20261205T175055Z_C18_entender.txt
	20261205T180057Z_C18_validar.txt

2. ¿Qué hizo la evolución con el plan nuevo y por qué? ¿Qué queda pendiente para que no vuelva a pasar?
	El optimizador queria un full scan, la evolucion ejecuto los 2 planes y los rechazo porque no supera el beneficio, porque da peores resultados que la linea base
	La cusa sigue ahi, habria que cambiar METHOD_OPT = FOR ALL COLUMNS SIZE 1

	20261205T180217Z_C18_observar.txt
	20261205T175048Z_C18_provocar.txt

## Parte G · Incidente 1 · INC-605
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**
	
## Parte G · Incidente 2 · INC-607
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte G · Incidente 3 · INC-609
- **Síntoma (con números):**
- **Playbook y pasos seguidos (herramientas y vistas):**
- **Causa raíz:**
- **Arreglo aplicado (órdenes exactas) y por qué ese:**
- **Verificación (archivo de evidencia con todo OK):**
- **Prevención (qué evitaría que se repita):**

## Parte H · Reflexión
1. De todo el laboratorio, ¿qué cambio dio más mejora por menos riesgo? Justifícalo con tus números.
	El caso 17 paso de 364,6 a 0,58ms, no se añade nada a la base, se puede volver a V1 si fallase.

	20261205T170540Z_C14_entender.txt
	20261205T170859Z_C14_validar.txt
	20261205T170826Z_C14_solucionar.txt
	20261205T170958Z_C14_observar.txt
	20261205T173116Z_C17_entender.txt
	20261205T173733Z_C17_validar.txt
	20261205T173200Z_C17_diagnosticar.txt
	20261205T173235Z_C17_solucionar.txt
	20261205T175055Z_C18_entender.txt
	20261205T180057Z_C18_validar.txt
	20261205T180217Z_C18_observar.txt
	20261205T175048Z_C18_provocar.txt

2. Un caso no evaluable (sin ★) que hayas hecho y qué aprendiste de él (opcional, cuenta para la certificación).

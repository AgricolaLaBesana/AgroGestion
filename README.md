# AgroGestión A70: diario de faenas, compras y existencias (versión 9.7)

Aplicación web (un único `index.html`) alojada en GitHub Pages, con la base de datos en Supabase. Funciona en móvil, tablet y PC.

## Qué incluye

### Versión 9.7: registros por Telegram (bandeja)
- Cualquier usuario con su **Telegram vinculado** (Usuarios → columna *Telegram* → **Vincular**; ahora se puede vincular a cualquier usuario, no solo a administradores) puede **enviar registros escribiendo al bot**, en formato libre. Los mensajes de chats sin vincular se ignoran.
- **Cómo se escribe**: trabajador(es), parcela, faena, día y horario, y si hubo, maquinaria y productos con su cantidad, en el orden que se quiera. Por ejemplo: *San Andrés arrancar batatas Fouad y Halid hoy de 5:30 a 11:00 y Pepe en La Sesenta tratamiento tractor atomizador Kdos 6 kilos*.
  - Reconoce los nombres de los maestros sin importar mayúsculas ni tildes, con nombres a medias («nico» → Nicolas) o con alguna letra cambiada; fechas («hoy», «ayer», «anteayer», «el lunes», «24/12»); horarios («de 5:30 a 11», «7-13», «peonada»); personas de una cuadrilla («cuadrilla de 12», «12 personas»); y cantidades («6 kilos», «2,5 l», «300 gramos», que se pasan a kg o l según el producto).
  - **Varios trabajadores** con la misma parcela, faena, día y horario: un registro para cada uno. Una **parcela nueva** o un **trabajador nuevo después de otros datos** empieza otro registro dentro del mismo mensaje. La fecha dicha en el mensaje vale para todos sus registros; **lo demás que no se diga queda en rojo** para completarlo.
  - El cultivo se toma de la campaña de la parcela en esa fecha (o el que se diga).
  - Si escribe un trabajador (rol Usuario) sin nombrar a nadie, el registro es suyo.
- **El bot contesta siempre** en uno o dos minutos con lo que ha entendido: cada registro, lo que falta (⚠) y las palabras que no ha reconocido. Escribiendo *ayuda* explica el formato.
- **📥 Bandeja de Telegram** (menú, administrador y supervisor, con contador): cada mensaje con su texto y debajo un registro por trabajador, editable en la propia fila (se guarda solo). Lo que falta sale en **rojo** y el estado dice «Falta: …» o «Listo».
  - Se completan trabajador, personas, parcela, cultivo, faena, fecha, horario (o peonada), maquinaria, productos con cantidad y observaciones.
  - **Pasar al Diario los marcados**: los registros listos entran **pendientes de validar**, creados por quien envió el mensaje, y siguen el camino de siempre (Revisar registros, validar, puntear, historial). **Descartar** los quita de la bandeja. Las vistas *Pasados al Diario* (con **Ver registro**) y *Descartados* guardan lo hecho.
- **«También se escribe»**: campo nuevo en Trabajadores, Parcelas, Cultivos, Faenas, Maquinaria y Productos (Maestros) con variantes y apodos separados por comas, que el bot también reconoce. Desde la bandeja se rellena solo:
  - lo reconocido por aproximación muestra «Escrito «fouat»» con un botón **Recordar**;
  - al elegir una faena que faltaba se puede indicar qué palabra del mensaje la significaba, para recordarla.
- El bot lee los mensajes con la misma tarea de cada minuto de los avisos. Se activan dos extensiones más de Supabase: **unaccent** (quitar tildes) y **fuzzystrmatch** (nombres parecidos). La copia de seguridad incluye `tg_mensajes` y `diario_bandeja`.
- Hay que ejecutar `actualizacion_v9_7.sql` (no borra datos) y subir el nuevo `index.html`.

### Versión 9.6: historial de cambios y orden estándar
- **Orden estándar de los listados** (si no se ordena de otra forma):
  - **Pantallas** (Diario, Diario · Cambios masivos, Revisar registros, Registros con filtros): **fecha más reciente primero → trabajador (A-Z) → hora de inicio**. Los registros sin hora van detrás, dentro de su trabajador y día.
  - **Informes en papel** (Semanal y Mensual por trabajador, Diario de un día): del primer día al último → trabajador → hora.
  - Pulsando un título se sigue ordenando por esa columna (y después por el orden estándar). Al volver a entrar, siempre el orden estándar.
- **Historial de cambios de cada registro del diario** (lo ven el administrador y el supervisor; los trabajadores no):
  - Cuando un registro se **modifica por primera vez**, se guarda la **copia original** (como estaba) y la nueva versión. Cada cambio posterior guarda otra versión, con fecha, hora y quién lo hizo (*Administrador 1, 2 o 3* o el nombre del usuario). Los registros que nunca se modifican no guardan copia. En los importados, el original es el importado.
  - Cuentan como cambio los datos del registro: fecha, trabajador, personas, parcela, cultivo, faena, horario, peonada, descanso, plus, superficie, observaciones, máquinas y productos (con cantidad y plaga). Los **cambios masivos** también, marcados como «cambio masivo». Los recálculos automáticos (tarifas, campañas) no.
  - **Validar** y **puntear** salen como líneas informativas («validado por Administrador 1»), sin copia nueva.
  - En el **Diario**, la columna **Cambios** muestra **✎2** (nº de cambios) en los registros modificados. Al pulsarlo se abre el historial. El filtro **Solo modificados** deja solo esos.
  - En el formulario del registro, el botón **🕘 Historial (N cambios)**.
  - El historial muestra, de lo más reciente a lo más antiguo, cada cambio con los campos que cambiaron (valor anterior tachado → nuevo resaltado) y la **original**. **Ver ficha completa** enseña todos los datos de esa versión.
  - **Registros borrados** (Administración): copia de cada registro borrado desde la app, quién lo borró y cuándo, con su historial anterior.
  - El historial empieza a contar desde que se instala esta versión, y no se puede modificar ni borrar desde la app. La copia de seguridad incluye las tablas nuevas `diario_historial` y `diario_hechos`.
- Hay que ejecutar `actualizacion_v9_6.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 9.5: avisos por Telegram de los partes de los trabajadores
- Cada vez que un **trabajador** (rol Usuario) envía un parte, los **administradores** que lo tengan activado reciben un mensaje en **Telegram** (Android e iPhone), aunque no tengan la app abierta. Los partes que meten el supervisor o los administradores no avisan.
- El mensaje lleva trabajador (y cuadrilla si es manijero), fecha, horario, horas, descanso, parcela, cultivo, faena y observaciones, **sin importes**, y un enlace que abre la app en **Revisar registros**. Un aviso por cada parte.
- **Horario de cada administrador** (por ejemplo de 07:00 a 22:00; puede pasar de medianoche). Fuera de su horario, los avisos esperan y le llegan todos al empezar el horario. Sin horario, llegan a cualquier hora.
- **Puesta en marcha** (una vez), en **Usuarios → 📱 Avisos por Telegram**:
  1. En Telegram, busca **@BotFather**, envíale `/newbot` y elige un nombre (por ejemplo *Avisos A70*) y un usuario que termine en *bot*. Te dará un **token**.
  2. Pega el token y pulsa **Guardar bot**. Debe salir «✅ Bot conectado: @…». El token queda guardado en la base de datos y no se puede leer desde la app.
  3. En la tabla de usuarios, columna **Avisos Telegram**, pulsa **Vincular** en cada administrador. Sale un enlace y un código QR: se abre **en su móvil** y en Telegram se pulsa **Iniciar**. A los pocos segundos queda «✅ Vinculado» con la casilla **Recibe avisos** marcada.
  4. Pon el horario si quieres y pulsa **Guardar** en su fila. **Prueba** envía un mensaje de prueba en el momento.
- Debajo de la tabla, **Últimos avisos de Telegram** muestra los 30 últimos con su estado: entregado, esperando su horario, enviando o no entregado (con el motivo, por ejemplo si alguien ha bloqueado el bot). Si Telegram falla, se reintenta cada minuto hasta 5 veces. El parte se guarda siempre, aunque falle el aviso.
- **Desvincular** deja de enviarle avisos. Solo se pueden vincular usuarios con rol Administrador.
- Funciona con dos extensiones de Supabase que activa el script: **pg_net** (envía los mensajes) y **pg_cron** (cada minuto envía los que esperaban a su horario, reintenta y completa las vinculaciones).
- Hay que ejecutar `actualizacion_v9_5.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 9.4: pantallas a todo el ancho
- Todas las pantallas ocupan **el ancho completo de la ventana** (antes tenían un máximo de 1.200 px y en monitores grandes quedaba un hueco a la derecha). En el Diario caben más columnas sin desplazarse.
- Los formularios que se abren encima (registro del Diario, albarán, factura…) mantienen su tamaño. El móvil y el parte del trabajador no cambian.
- Solo cambia `index.html` (la base de datos es la misma de la 9.2).

### Versión 9.3: altas sobre la marcha y «Vigente desde»
- **Maestros → Maquinaria, Trabajadores y Productos**: columna nueva **Vigente desde**, con la fecha desde la que está vigente la tarifa actual.
- **Dar de alta sin salir del formulario**: en estas listas desplegables, la última opción es **«➕ Nuevo…»**:
  - **Albarán de proveedor**: *Nuevo proveedor* (formulario corto con los datos del proveedor) y, en cada línea, *Nuevo producto*.
  - **Diario**: *Nuevo producto* en las líneas de productos aplicados.
  - **Producto → Composición**: *Nueva materia activa* (formulario corto: nombre, tipo, límite kg/ha y años).
  - **Calendario → evento**: *Nueva materia activa* en cada línea.
- El **producto nuevo** se da de alta con el **formulario completo de Productos**. Al guardarlo sigue abierto para poner la composición (con su propia opción de materia activa nueva) y el precio. Al pulsar **Cerrar** vuelves al albarán o al registro, con el producto ya elegido en la línea.
- Lo nuevo queda elegido en la lista donde lo pediste. Si cierras el alta sin guardar, la línea queda como estaba.
- Los filtros de las pantallas no se pierden al dar algo de alta.
- Solo el administrador y el supervisor ven estas opciones; el parte del trabajador no.
- Solo cambia `index.html` (la base de datos es la misma de la 9.2).

### Versión 9.2: filtro por cultivo en el Diario
- El **Diario** (y *Diario · Cambios masivos*) tiene un filtro nuevo, **Cultivo**, entre *Parcela* y *Faena*. Es progresivo como los demás: al elegir un cultivo, la lista de parcelas solo muestra las que tienen registros de ese cultivo, y al revés.
- Los totales, *Ir al final* y los cambios masivos tienen en cuenta el cultivo.
- Hay que ejecutar `actualizacion_v9_2.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 9.1: Diario · Cambios masivos
- El **Diario** queda con los filtros, la lista, la validación (de uno en uno o en bloque), *Ir al inicio / al final*, el punteo y abrir cada registro. **Ya no tiene la barra de cambios masivos.**
- Nueva entrada de menú **🔁 Diario · Cambios masivos**, **solo para administradores**. Es la misma pantalla del Diario, con todos sus filtros, más la barra de cambios, que se aplica a **todos los registros del filtro actual** tras confirmar cuántos son:
  - **Cambiar parcela** y **Cambiar faena**, como hasta ahora.
  - **🚜 Añadir máquina o apero a todos**: se suma a la maquinaria que ya tenga cada registro. Los registros que ya la tienen no la repiten y los de manijeros se saltan.
  - **Sustituir** una máquina **por** otra en los registros que la tengan (si un registro ya tenía la nueva, solo se quita la antigua).
  - El coste de maquinaria se recalcula. Los registros cambiados quedan **punteados solo por el administrador** que hace el cambio, como cuando se modifica un registro a mano.
- El supervisor ya no puede hacer cambios masivos (ni desde la app ni desde fuera; la base de datos lo impide).
- Hay que ejecutar `actualizacion_v9_1.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 9.0: eventos sin hacer y materias activas
- **Un evento (faena) que no se marca como hecho sigue abierto**: cuando pasa su fecha de fin, se alarga en el calendario día a día (⏳ con borde rojo) hasta que alguien lo marque como hecho.
  - En la lista sale como **«Retrasado N días»**, y la ficha lo explica.
  - Si llega el periodo del año siguiente sin haberlo marcado, el antiguo deja de alargarse y queda en el histórico como **«no hecho»**.
  - Las **recomendaciones no se alargan**: mantienen su periodo y, si pasan sin marcar, salen como «Vencido sin hacer».
- **Los productos de un evento se refieren a su materia activa**:
  - Cada línea es una **materia activa** con su **dosis en kg de materia activa por ha**. El **producto comercial** es opcional y solo de referencia, porque vale cualquier producto con esa materia activa.
  - Al elegir el producto se pone sola su materia activa principal. Al elegir la materia activa, la lista de productos solo muestra los que la contienen. Debajo se ve la equivalencia (por ejemplo «≈ 3 kg/ha de Oxicloruro 50»).
  - **Existencias**: la ficha suma la materia activa que hay en almacén en **todos los productos que la contienen** (cantidad × densidad × % de la composición, igual que en *Materias activas aplicadas*). La compara con dosis × ha y detalla cuánto aporta cada producto.
  - **Desde el Diario**: cada producto del registro se convierte en sus materias activas, con la dosis de m.a. por ha calculada con la superficie trabajada.
  - Para todo esto, los productos tienen que tener su **composición** en *Maestros → Productos*.
  - Los eventos que ya tenían productos se pasan solos a la materia activa principal de cada producto, con la dosis convertida. Si un producto no tenía composición, la línea queda marcada como «sin materia activa» hasta que se edite.
- Hay que ejecutar `actualizacion_v9_0.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 8.9: calendario de eventos y recomendaciones
Nuevo menú **📅 Calendario**, **solo para administradores**. El supervisor y los trabajadores no lo ven, y la base de datos tampoco les deja leerlo.
- **Eventos**: faenas que se repiten **cada año** en las mismas fechas (por ejemplo *Tratamiento Clareta* del 15/07 al 31/07). Tienen tipo, título, periodo (día y mes de inicio y fin; puede pasar de diciembre a enero), ámbito (**todo un cultivo** o **una parcela**), faena, productos con su **dosis por ha** (opcional), días de **aviso previo** y nota.
- **Recomendaciones**: agenda que se repite cada año, sin faena (encargar productos, subir o bajar el riego, ITV de un tractor, seguro…). Su ámbito puede ser un cultivo, una parcela o **general**. Llevan periodo (por ejemplo una o dos semanas), aviso previo y nota.
- **Tipos con color**: tratamiento, abonado, riego, compras, maquinaria, labores y otros. Arriba se filtra por tipo.
- **Vistas**:
  - **Calendario mensual**: cada día muestra sus eventos. Las recomendaciones llevan borde discontinuo y 🔔, y lo hecho sale tachado.
  - **Próximos eventos**: lo que toca en las próximas 8 semanas, lo que está en curso y lo **vencido sin hacer**.
  - Se pueden **imprimir** las dos.
- **Ficha** de cada evento, pulsándolo: periodo, ámbito, faena, productos, nota y estado del año.
  - **✓ Marcar hecho**, con nota opcional («con retraso por lluvia»): queda **quién lo marcó (Administrador 1, 2 o 3)** y cuándo.
  - Histórico de años anteriores, **Editar** y **⏸ Pausar** (deja de salir y de avisar, pero se conserva; «Ver pausados» los muestra).
  - Cada año empieza sin marcar.
- **Existencias**: si un evento lleva productos con dosis, la ficha calcula lo que hará falta (dosis × ha) y lo compara con lo que hay en almacén. Usa las ha de la parcela o, para un cultivo, las de sus parcelas con campaña ese año. Si no llega, avisa.
- **Aviso en el menú**: el contador junto a *Calendario* suma lo vencido sin hacer, lo que está en curso y lo que empieza dentro de su plazo de aviso. Dentro, el aviso dice también cuántos tienen existencias insuficientes.
  - Lo que terminó antes de crear el evento no cuenta como vencido.
- **Desde el Diario**: al abrir un registro guardado, el botón **📅 Añadir al calendario** abre el formulario de evento con la faena, la parcela, el cultivo y los productos ya puestos. Propone como periodo una semana antes y otra después de la fecha del registro, y calcula la dosis por ha con la superficie trabajada. El evento queda enlazado al registro.
- La copia de seguridad incluye las tablas nuevas (`eventos`, `evento_productos`, `evento_hechos`).
- Hay que ejecutar `actualizacion_v8_9.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 8.8: punteo del diario por tres administradores
- En **Usuarios** hay una columna nueva, **Nº administrador**: se pone *Administrador 1*, *2* o *3* a usuarios con rol Administrador (cada número a uno solo). Los tres tienen las mismas atribuciones en todo.
- Cada registro tiene tres casillas de **punteo** (1, 2 y 3), una por administrador. Cada uno **solo puede marcar o desmarcar la suya**, pero ve las de los otros. El supervisor y los administradores sin número las ven pero no las cambian.
  - Salen en el **Diario** (columna *Punteado*, junto a la fecha), en **Diario de un día** y en **Semanal por trabajador**. Al imprimir solo aparecen los números de quien lo ha punteado (por ejemplo «1 3»).
  - En *Diario de un día* y *Semanal por trabajador*, el botón **☑ Puntear todos** puntea con tu número todos los registros del informe.
- **Automático:**
  - Un registro que **añade** un administrador numerado queda punteado por él. Los partes de los trabajadores entran sin puntear.
  - **Validar** un registro (Revisar registros o Diario) lo puntea el administrador que valida.
  - Si alguien **modifica** un registro (fecha, trabajador, parcela, cultivo, faena, horario, personas, descanso, plus, superficie, observaciones, máquinas o productos), **se quitan los punteos de los demás** y queda punteado solo por quien lo modifica (o por nadie, si lo modifica el supervisor). Guardar sin cambiar nada no quita punteos, y los recálculos automáticos (tarifas, campañas) tampoco.
  - Los cambios masivos de parcela o faena del Diario cuentan como modificar.
- Hay que ejecutar `actualizacion_v8_8.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`. Después, asigna los números en **Usuarios**.

### Versión 8.7: varias máquinas por registro
- En cada registro del **Diario** se pueden poner **varias máquinas y aperos** (por ejemplo *Tractor Case 165* + *Grada de discos*). Ya no hace falta dar de alta una máquina para cada combinación de tractor y apero.
  - En el formulario, la sección **🚜 Maquinaria y aperos** muestra las elegidas (con **×** para quitarlas) y una lista **+ añadir máquina o apero**. Lo mismo en **Revisar registros** y en el **parte de trabajo** del trabajador.
  - **Todas cuentan las horas del registro.** El coste de maquinaria es horas × (suma de los €/h de cada una a la fecha del registro). Si alguna no tiene tarifa, el registro sale con el aviso **«sin tarifa»**, como antes.
  - Los manijeros siguen sin poder llevar maquinaria (al cambiar un registro a un manijero, se le quitan las máquinas).
  - En el Diario y en los informes, la columna *Maquinaria* muestra «Tractor Case 165 + Grada de discos». *Horas máquina* son las horas del registro con maquinaria (no se multiplican por el número de máquinas).
- **Costes agrupados → Agrupar por: Máquina / apero**: registros, horas, €/h medio y coste de cada máquina por separado.
- Las máquinas que ya tenían los registros pasan solas a la tabla nueva `diario_maquinas` (y la copia de seguridad la incluye). Los costes no cambian.
- Hay que ejecutar `actualizacion_v8_7.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 8.6: comparativa entre campañas
En **Resumen por cultivo**, debajo del resumen, hay dos gráficos nuevos. Solo cuentan los registros validados; la campaña de cada registro es la de su parcela o, si no tiene, el año de su fecha.
- **Comparativa entre campañas**: barras por cultivo, una por campaña.
  - **Tipo de gasto**: *Todos (apilado)*, con sueldos, abonos, resto de productos y maquinaria dentro de cada barra; o *Total*, *Sueldos*, *Abonos*, *Resto de productos* o *Maquinaria*, con una barra simple por campaña (del azul claro, la más antigua, al oscuro, la más reciente).
  - Botón **€ / €/ha**, casillas de **campañas** (por defecto las 4 últimas) y casilla **Incluir «Sin cultivo»**.
  - Debajo, la tabla con las cifras y la variación de la última campaña marcada frente a la anterior (rojo si sube, verde si baja).
- **Evolución del coste de una campaña frente a la media**: eliges cultivo, campaña y tipo de gasto. Un gráfico de áreas muestra el gasto acumulado mes a mes de esa campaña y la media de **todas las campañas anteriores** de ese cultivo. Arriba, el acumulado hasta el último mes con gasto, la media al mismo mes, la diferencia en % y la media de la campaña completa. Debajo, la misma comparación para todos los cultivos de esa campaña.
  - Los meses se cuentan desde el inicio de la campaña de cada parcela (enero si el registro no tiene campaña), así se comparan bien campañas que empiezan en fechas distintas.
- **Hectáreas**: las de las parcelas con campaña de ese cultivo ese año, más las parcelas con registros de ese cultivo sin campaña. Mientras falten superficies en *Maestros → Parcelas*, la evolución se muestra en € y la comparativa avisa de qué cultivos y campañas faltan.
- Hay que ejecutar `actualizacion_v8_6.sql` (hoy `actualizacion_v9_7.sql`, no borra datos) y subir el nuevo `index.html`.

### Versión 8.5: copia de seguridad
- **Administración → 💾 Copia de seguridad** (solo administrador): descarga un `.zip` con `AgroGestion_datos.xlsx` (una hoja por tabla, más `diario_detalle` con nombres e importes y `resumen_copia`), la carpeta `pdfs/` con las facturas, el módulo de Access `ImportarCopiaA70.bas` y un `LEEME.txt`.
- **Para pasarla a Access:** descomprime el zip. Abre una base de datos en blanco y ve a Visual Basic → Archivo → Importar archivo → `ImportarCopiaA70.bas`. Ejecuta `ImportarCopiaA70` (F5) y elige el Excel. Cada hoja se importa como una tabla `a70_<hoja>`, y una tabla `a70_` que ya exista se sustituye.
- No incluye las cuentas de acceso (están en Supabase → Authentication). La app no tiene función para restaurar copias.
- No hace falta ningún SQL nuevo.

### Versión 8.4
- **Semanal por trabajador**: cada registro tiene un botón **✎** para abrirlo y editarlo. Al guardar, el informe se actualiza solo. El botón no sale al imprimir. Solo cambia `index.html`.

### Versión 8.3
- **Nuevo informe en pantalla «Parcelas sin campaña»**: eliges la campaña (año) y lista las parcelas que **no tienen ninguna campaña de ese año** (sin cultivo asociado). No incluye los centros de gasto, que van por año natural sin cultivo. Para cada parcela muestra su superficie, su última campaña anterior, cuántos registros tiene en ese año y el último, y un botón **+ Crear campaña** que abre el alta con el año y la parcela ya elegidos.
- **Nueva campaña en Maestros → Campañas**: primero se elige el **año de la campaña** y después la **parcela**, que solo muestra las parcelas (no centros de gasto) que aún no tienen campaña de ese año. Propone el inicio (el día siguiente al fin de su campaña anterior, o el 1 de enero) y el cultivo de su campaña anterior. Editar una campaña existente sigue igual.
- Hay que subir el nuevo `index.html` (la base de datos no cambia respecto a la 8.1).

### Versión 8.2
- **Cierre de campaña desde el Diario**: en el registro, la lista **🏁 Último día de campaña de esta parcela** tiene dos opciones (antes pide confirmación mostrando lo que va a hacer):
  - **Cerrar la campaña de este registro**: la cierra en la fecha del registro (si no estaba creada, la crea desde el 1 de enero de su año, o desde el día siguiente al fin de la anterior si esta acaba después) y **abre sola la siguiente** (año + 1, mismo cultivo) desde el día siguiente, sin fecha de fin. Si ya existe una campaña posterior, no la duplica.
  - **Cerrar la campaña anterior**: el registro pasa a ser el último día de la campaña del año anterior. Ejemplo: registro del 24/01/2026 en la campaña 2026 → la 2025 termina el 24/01/2026; si no existía, se crea del 01/01/2025 al 24/01/2026. Si la 2026 estaba creada y empezaba antes, su inicio pasa al 25/01/2026.
  - Para crear una campaña, el registro tiene que tener cultivo.
- **Pago semanal**: en cada trabajador y día, una segunda línea con la **hora de entrada y la de salida** de su jornada (primera entrada y última salida si tiene varios registros ese día; «+1» si termina al día siguiente).
- Solo cambia `index.html`.

### Versión 8.1
- Arreglado el error **«canceling statement due to statement timeout»** (por ejemplo en *Ir al final* del Diario). Las reglas de permisos de la base de datos comprobaban el rol del usuario **en cada fila**; ahora lo comprueban una vez por consulta. Las consultas del Diario pasan de ~0,7 s a ~0,03 s (medido con los 24.951 registros), y los totales, filtros y resumen también van mucho más rápidos. Los permisos son los mismos.
- Hay que ejecutar `actualizacion_v8_1.sql` (hoy `actualizacion_v9_7.sql`) y subir el nuevo `index.html`.

### Versión 8.0
- **Cambios masivos en el Diario** (desde la v9.1, solo administradores, en *Diario · Cambios masivos*): bajo los filtros aparece **«Registros del filtro actual: N»** con una lista **Nueva parcela** + botón **Cambiar parcela** y otra **Nueva faena** + botón **Cambiar faena**, independientes. El cambio se aplica a **todos los registros del filtro actual** (pendientes, validados e importados) tras confirmar el número. Al cambiar de parcela, la campaña y el cultivo se recalculan con los de la nueva parcela. Los importes no cambian.
- **⏮ Ir al inicio / Ir al final ⏭**: saltan a los 100 primeros o a los 100 últimos registros del filtro actual.
- **Último día de campaña desde el Diario** (ampliado en la v8.2).
- **Maestros**: no se puede borrar ningún dato que esté usado en el diario, campañas, albaranes, facturas, composiciones de productos o en otro maestro (la base de datos lo impide; sale «está en uso, márcalo como inactivo»). Al cambiar el nombre de una parcela, faena, trabajador, etc., todos sus registros muestran el nombre nuevo, porque el diario guarda la referencia y no el nombre.

### Versión 7.9
- Arreglado: al abrir una **nueva factura de proveedor** después de haber abierto otra que ya tenía albaranes, el proveedor quedaba bloqueado y no se podía elegir.
- El formulario del **Diario** es más ancho (820 px en ordenador; en el móvil sigue ocupando la pantalla).
- No cambia la base de datos: solo hay que subir el nuevo `index.html`.

### Versión 7.8: grupos de faena
- Nueva tabla **Grupos de faena** en *Maestros y tarifas*, con los grupos que ya tenían las faenas (53 en los datos importados) (COGIDA, LABORES, PODA DE INVIERNO…). Se pueden añadir, renombrar o desactivar.
- Al dar de alta o editar una **faena**, el grupo se elige de una **lista desplegable** y es **obligatorio**.
- Las faenas que no tenían grupo pasan a **SIN GRUPO**, para que les asignes el suyo.
- Si se renombra un grupo, todas sus faenas y los informes (*Costes agrupados → Grupo de faena*) lo reflejan.

### Versión 7.7
- **Pago semanal:** en los manijeros, cada día aparece como **personas / horas** (por ejemplo «12 / 85,00»), con el mismo tamaño de letra.
- **Punto de millar** en todas las cifras de informes y pantallas (también en las de cuatro cifras: 3.691,50 €). Los CSV exportados no llevan punto de millar, para que Excel los lea como números.
- Arreglado el botón **Salir**, que no cerraba la sesión.
- No cambia la base de datos: solo hay que subir el nuevo `index.html`.

### Novedades de la versión 7.6
- **Descanso:** en cada registro, campo *Descanso (min)*, en minutos enteros, que se resta de las horas. En una **peonada**, el descanso alarga la hora de fin (las horas siguen siendo las de la peonada).
- **Plus de manijero editable:** al dar de alta o editar un registro de un manijero, el plus del día sale con el valor de la tarifa y se puede **bajar** (nunca subir por encima de la tarifa; la base de datos lo impide). Se paga una vez al día; si se rebaja en cualquier registro de ese día, vale el rebajado. Solo lo cambian el Administrador y el Supervisor.
- **Tarifas de trabajadores con hasta 6 decimales** (€/hora).
- **Plagas / motivos:** nueva lista en *Maestros y tarifas → Plagas / motivos*. En cada producto aplicado se elige de la lista; con el botón **+** junto a la lista se añade una nueva sin salir del registro. Las plagas que ya estaban escritas se pasan solas a la lista.
- **Pago semanal y Semanal por trabajador:** en los manijeros, las horas son **horas × personas** de la cuadrilla, y en cada día aparece el nº de personas.
- **Informes nuevos (papel):**
  - **Mensual por trabajador** (folio vertical): mes y año y trabajador; una fila por día trabajado con día (dd/mm y día de la semana), hora de inicio (la primera), hora de fin (la última), descanso, total horas y sueldo del día, y el total del mes. Solo registros validados.
  - **Diario de un día** (folio apaisado): todos los registros de ese día con trabajador, parcela y cultivo, faena, horario, descanso, horas, personas, horas × personas, salario (con el plus), maquinaria y su coste, productos con cantidad y plaga, coste de productos, total, observaciones y estado. Los pendientes salen en gris y no se suman.

### Novedades de la versión 7.5: el Diario como hoja de cálculo
- El **Diario** es una tabla con las columnas: Fecha, Parcela, Faena, Trabajador, Personas (solo en manijeros), H_inicio, H_fin (+1 si pasa de medianoche), Horas, Salario, Campaña (* = sin campaña definida), Observaciones, Maquinaria y Producto.
- **Ordenar:** pulsando un título se ordena; pulsando otra vez se invierte (▲ ascendente, ▼ descendente). El orden se aplica a **todos** los registros filtrados, no solo a los cargados, y la app lo recuerda.
- Carga **100 filas** cada vez ("Cargar 100 más"). Arriba, una fila de **totales** (registros, horas y salario) de todo lo filtrado.
- **Columna de estado** a la izquierda: casilla para validar en bloque y 🟠 pendiente, ✓ validado, 📥 importado, 🗑 marcado para borrar. Al pulsar una fila se abre su formulario.
- Nuevo filtro **Campaña**; por defecto, la del año actual. Ojo: una campaña que empezó en diciembre y es del año siguiente (por ejemplo naranjos 2027) no sale con el filtro en 2026; elige su año o "Todas".

### Novedades de la versión 7.4: filtros progresivos
- En **todas las pantallas con filtros**, cada lista (trabajador, parcela, cultivo, faena, producto, tipo de materia, proveedor…) muestra solo lo que aparece en los registros que cumplen **los demás filtros**: fechas, estado, campaña y el resto de listas.
  - Ejemplo: en el Diario, con *Desde* 01/11/2026 solo salen los trabajadores y parcelas con registros desde esa fecha. Al elegir una parcela, en *Trabajador* solo quedan los que trabajaron en ella, y al revés.
  - Si lo que tenías elegido se queda sin registros al cambiar otro filtro, vuelve a "Todos" y la app avisa.
  - Se aplica en Diario, Revisar registros, Registros con filtros, Costes agrupados, Costes por campaña, Cuaderno de campo, Materias activas, Avisos de límites, Semanal por trabajador (solo quien trabajó esa semana), Albaranes, Facturas, Compras anuales e Inventario y ajustes.
- El **Diario** tiene filtros de fechas, campaña, trabajador, parcela, **faena**, **producto** y estado.

### Novedades de la versión 7.3
- **Usuarios sin correo:** en Supabase se crean con un correo inventado terminado en **@a70.local** (por ejemplo `juan@a70.local`, con *Auto Confirm User*). En la app entran escribiendo solo **juan** y su contraseña. Quien tenga correo real sigue entrando con él. Si alguien olvida la contraseña, se cambia en Supabase (*Authentication → Users → el usuario*), porque a esos correos no llega nada.
- **Pantalla de inicio:**
  - El **Administrador** entra en **Resumen por cultivo**: totales y un gráfico de barras por cultivo con **sueldos, abonos, resto de productos y maquinaria**, más la tabla con las cifras.
    - Por defecto muestra lo **en curso**: en cada parcela, su campaña abierta hoy; si no tiene campaña abierta, el año natural actual. Con el filtro se elige otra campaña (año). Solo cuentan los registros validados.
    - Los **abonos** son los productos de tipo *Fertilizante (abono)* en *Maestros → Productos*; el resto de tipos (fitosanitarios, semillas, otros) van a "resto de productos". Lo que no tiene cultivo sale como **Sin cultivo**.
  - El **Supervisor** entra en el **Diario**.
- **Diseño:** sin la banda verde superior. El título, el usuario, la versión, la fecha de hoy y el botón *Salir* están encima del menú de la izquierda, y el menú es más compacto. En el móvil queda una barra blanca fina con ☰.

### Versión 7.2
- **Revisar registros** muestra solo los registros pendientes de validar.

### Novedades de la versión 7: importación del diario antiguo
- **Registros importados:** los 24.951 registros del sistema anterior (2020–2026) se cargan como *importados*. Conservan sus horas, nº de personas, unidades, precio e **importe original**, y vienen ya validados. Cuentan en todos los informes.
  - Los de 2024 a 2026 tienen horario; los anteriores y los de importe fijo (plus de manijero, destajos) aparecen "sin horario".
  - **Se pueden editar** (Administrador y Supervisor): fecha, trabajador, parcela, cultivo, faena, superficie, máquina, productos y observaciones. Cuentan a todos los efectos: informes, existencias y PMP de productos, cuaderno de campo, avisos de límites y coste de maquinaria.
  - **No se pueden modificar** las personas, las horas (ni el horario) ni el salario original. La base de datos lo impide aunque se intente.
  - El coste de máquina se calcula como horas × €/h de la máquina. En los registros de importe fijo, que no tienen horas, ese coste es 0.
- **Parcelas:** nuevo campo **tipo**, que puede ser *Parcela* o *Centro de gasto* (almacenes, maquinaria, obras, casetas…).
- **Faenas:** nuevo campo **grupo** (COGIDA, PODA DE INVIERNO, PORTE…). En *Costes agrupados* se puede agrupar por grupo de faena. Desde la v7.8 el grupo se elige de la tabla *Grupos de faena*.
- **Tarifas:** se crea la tarifa €/h actual de cada trabajador (último €/jornal ÷ 6,5) para los partes nuevos. El plus de manijero hay que ponerlo a mano en Maestros → Trabajadores.

**Cómo importar:**
1. Ejecuta `actualizacion_v9_7.sql`, que no borra datos (o `schema.sql` si empiezas de cero).
2. Descomprime `importacion_diario.zip` y ejecuta sus archivos SQL en orden, del 1 al 9 (ver `LEEME_importacion.txt`).
3. El último archivo compara año a año con el Excel: todas las filas deben decir **OK**.

### Novedades de la versión 6.2
- Al **crear o modificar una campaña**, todos los registros del diario de esa parcela entre su inicio y su fin pasan a esa campaña **y a su cultivo**, estén validados o no.
- Un parte nuevo guardado sin cultivo en una parcela con campaña toma automáticamente el cultivo de la campaña.

### Novedades de la versión 6.1: parte de trabajo para los trabajadores
- El rol **Usuario** (trabajador) solo ve una pantalla: **Parte de trabajo**, con el botón "+ Nuevo parte de trabajo". No tiene menú.
- **Lo que no ve:** partes anteriores, importes por hora, plus de manijero, precios de productos, existencias ni avisos de límites.
- **Fechas:** solo puede meter partes de **hoy y de los 7 días anteriores**.
- **Si se equivoca,** mete otro parte corregido del mismo día y lo indica en *observaciones*. El supervisor borra el erróneo desde *Revisar registros* o *Diario*.
- Tras guardar ve un resumen de los partes metidos en esa sesión (fecha, parcela, faena, horas), sin importes.
- Está protegido también en la base de datos: aunque alguien lo intentara desde fuera de la app, un usuario no puede leer el diario ni modificar partes guardados.

### Novedades de la versión 6
- **PDF de cada factura de compra**: en la factura, "Subir PDF", "Ver PDF", "Sustituir" y "Quitar" (máx. 10 MB). Se guarda en Supabase Storage, en una carpeta **privada** llamada `facturas` que se crea sola. Solo la ven el Administrador y el Supervisor. En la lista de facturas, 📎 indica que tiene PDF.
- **Límites por ha y parcela** (en *Maestros*):
  - En cada **producto**: dosis máxima por aplicación (ud/ha), nº máximo de aplicaciones por campaña y máximo acumulado por campaña (ud/ha).
  - En cada **materia activa**: límite de kg/ha acumulados en la parcela en N años (por ejemplo, cobre: 28 kg/ha en 7 años).
  - Al guardar un registro del Diario que supera algún límite, la app **avisa y pregunta si guardar igualmente**.
  - El informe **Avisos de límites** (pantalla) lista todos los casos, con un contador en el menú. Pulsando un aviso se abre su registro.
  - Las dosis por ha se calculan con la superficie trabajada del registro o, si no se indica, con la de la parcela.

### Novedades de la versión 5
- **Nombres nuevos**: los registros de trabajo se llaman **Diario** y los tipos de faena se llaman **Faenas**, tanto en la app como en la base de datos. En Supabase las tablas pasan de `faenas` a `diario` y de `tipos_faena` a `faenas`.
- **Materias activas** (*Maestros*):
  - Tipos de materia activa: insecticida, fungicida, herbicida, hongo, abono N/NP/NPK, microelementos…
  - Materias activas, cada una con su tipo.
  - En cada **producto**, su **composición** (varias materias activas con su %), su densidad (en líquidos, para pasar litros a kg), el plazo de seguridad y el stock mínimo.
- **Proveedores**, **albaranes** y **facturas** (*Compras y existencias*):
  - El albarán se registra al recibir la mercancía, con nº, fecha y líneas de producto, cantidad y precio (base imponible, sin IVA). Después se asocia a su factura.
  - La factura recoge el nº del proveedor, la fecha y **nuestro nº**, que es automático (AAAA/0001) y editable. Desde ella se añaden los albaranes pendientes de ese proveedor o se crean nuevos. El total se calcula solo.
- **Existencias** = compras + ajustes − productos aplicados en el Diario.
  - Se valoran al **precio medio ponderado (PMP)**, que se recalcula desde la fecha de cada albarán. Si se mete un albarán atrasado, todo lo posterior se recalcula.
  - El coste de los productos en el Diario sale de ese PMP. El precio manual de Maestros solo se usa si un producto aún no tiene compras ni inventario.
- **Inventario y ajustes**: inventario inicial (con precio), regularización por recuento (calcula la diferencia con lo que dice la app), mermas y otros.
- **Avisos**: productos **bajo stock mínimo** (contador en el menú Existencias) y aviso en el Diario si se aplica más producto del que hay.
- **Cuaderno de campo**: en cada producto aplicado se indica la **plaga o motivo**. Hay un informe imprimible con materias activas, dosis/ha, plazo de seguridad y fecha de fin de plazo.
- **Informes nuevos**:
  - **Existencias** a una fecha, con valor y movimientos de cada producto al pulsar en él.
  - **Compras anuales** por proveedor, producto, mes, factura o detalle, según fecha de albarán o de factura.
  - **Materias activas aplicadas**: kg y kg/ha por parcela, campaña y materia, útil para controlar el cobre en ecológico.
- Compras y existencias solo las ven y modifican el Administrador y el Supervisor. Borrar es solo del Administrador; el Supervisor puede solicitarlo.

### Lo anterior

- **Registros de faena**: cada registro es un trabajador e incluye fecha, parcela, cultivo, faena, hora de inicio y de fin, maquinaria, productos y observaciones.
  - Las horas se calculan solas y admiten turnos que pasan de medianoche (22:00 → 05:00 = 7 h). La fecha del registro es el día en que **empieza** el trabajo.
  - **Peonada**: se marca la casilla y basta con la hora de inicio. La hora de fin se pone sola (inicio + duración de la peonada). La duración (6,5 h) se cambia en *Maestros → Peonada* y queda con histórico.
- **Trabajadores**:
  - **Individual**: cobra sus horas × su €/h. Es el único que puede llevar maquinaria.
  - **Manijero**: se indica el nº de personas de la cuadrilla, contándole a él. Cobra personas × horas × su €/h, más un **plus por cada día trabajado** que se aplica una sola vez al día.
  - El €/h y el plus tienen histórico: una tarifa nueva solo afecta a los registros desde su fecha.
- **Roles**:
  - **Administrador** (puede haber varios): todo, incluido borrar y gestionar usuarios.
  - **Supervisor**: ve, añade y edita en todas las tablas, valida los registros y marca lo que hay que borrar. No borra.
  - **Usuario** (trabajador): solo mete partes de trabajo (hoy y 7 días atrás); no ve nada más del programa.
- **Validación**: lo que registra un Usuario queda *pendiente de validar* y no cuenta en los informes hasta que se valida. Lo que registran el Administrador o el Supervisor queda validado directamente.
- **Menú**: Faenas · Revisar registros · *Informes en papel* (pago semanal y semanal por trabajador) · *Informes en pantalla* (registros con filtros, costes agrupados y costes por campaña) · *Administración*.
- **Revisar registros** (Administrador y Supervisor): una tabla editable **solo con los registros pendientes de validar**. Al validar uno, desaparece de la lista. Los ya validados (incluidos los importados) se consultan y editan desde *Diario*.
  - Se filtra por periodo, trabajador y parcela (por defecto, todos los pendientes), y se ordena pulsando en Fecha, Trabajador, Parcela, Faena o Estado.
  - Cada fila se edita en la propia tabla y se guarda con **Guardar**. La fila se resalta en amarillo al cambiarla.
  - Se valida con **✓ Validar**, que también guarda los cambios pendientes de la fila, o en bloque con los seleccionados.
  - Los productos se editan con ✎.
- **Campañas** (*Maestros → Campañas*): parcela, cultivo y variedad, fecha de inicio, fecha de fin (el último día de recolección; se deja vacía mientras está en curso) y **campaña (año)**.
  - Al crearla se elige si es del **año de inicio** o del **año siguiente**. Por ejemplo, unos naranjos cuya campaña empieza en diciembre de 2026 → campaña 2027. El año se puede corregir a mano.
  - Un registro pertenece a la campaña de su parcela si su fecha está entre el inicio y el fin. Una parcela puede repetir cultivo cada campaña (naranjos) o cambiarlo (batata, luego girasol).
  - Si la fecha del registro no cae en ninguna campaña de su parcela, su campaña es **el año de la fecha del registro**.
  - Al crear, cambiar o borrar una campaña, los registros de esas fechas cambian de campaña automáticamente.
  - No se permiten dos campañas con fechas solapadas en la misma parcela.
- **Informes**:
  - **Pago semanal** (A4 vertical): de sábado a viernes, eligiendo el viernes de pago. Una fila por trabajador con el total €, las horas y las horas de cada día.
  - **Semanal por trabajador** (A4 apaisado): las faenas se agrupan por día, cada día con su subtotal de horas y salario, y al final van las sumas totales.
  - **Registros con filtros** (pantalla): se filtra por fechas, parcela, cultivo, faena, trabajador y estado. Muestra el detalle con la campaña y los totales, y se puede exportar a CSV o imprimir.
  - **Costes por campaña** (pantalla): gastos de cada parcela por cultivo y campaña (salarios, maquinaria, productos, total y €/ha). Opcionalmente incluye, por año, los gastos que no caen en ninguna campaña definida.
  - La campaña (año) aparece también en las faenas y en la tabla de revisión, se puede usar como filtro en *Registros con filtros* y como agrupación en *Costes agrupados*.
  - **Informes de costes** por parcela (€/ha), cultivo, faena, mes o trabajador, y cuaderno de productos aplicados. Se exportan a CSV y se pueden imprimir (apaisado).
  - **Anchos de columna**: en *Maestros → Anchos de informes* se fija el ancho de cada columna en milímetros, para cada informe. Los cambia el Administrador o el Supervisor y se aplican a todos los usuarios. Si una columna se deja vacía, su ancho es automático. La app avisa si la suma no cabe en el papel (190 mm en vertical, 277 mm en apaisado).
  - Los informes no muestran el nombre de la empresa.

## Archivos

| Archivo | Para qué |
|---|---|
| `schema.sql` | Crea toda la base de datos en Supabase. ⚠ Si ya existía, **borra todos los datos** de AgroGestión y empieza de cero (los usuarios de acceso se conservan) |
| `index.html` | La aplicación (hay que pegar la clave de Supabase) |
| `actualizacion_v9_7.sql` | Si ya tienes instalada una versión anterior (v6 a v9.6): aplica todos los cambios hasta la v9.7 **sin borrar nada**. Se puede ejecutar más de una vez |
| `importacion_diario.zip` | Scripts para cargar el diario antiguo (ejecutar después de la actualización) |

Las migraciones de versiones anteriores ya no hacen falta: con `schema.sql` se instala la versión completa.
La app muestra su versión debajo del botón *Entrar* y encima del menú (ahora **v9.7**). Si no la ves actualizada, recarga con Ctrl + F5.

---

## Paso 1: Supabase (base de datos)

1. Abre el **SQL Editor** (https://supabase.com/dashboard/project/uducvdpewerspqupukfh/sql/new), pega el contenido completo de `schema.sql` y pulsa **Run**.
   - Supabase avisará de que el script contiene operaciones destructivas: confírmalo. Es lo esperado, porque borra los datos anteriores.
   - Debe terminar con *Success*.
2. **Usuarios:** los de *Authentication* se conservan. Para un trabajador sin correo, usa `nombre@a70.local`. El más antiguo queda como **Administrador** y el resto como **Usuario**. Si no tienes ninguno, créalo en **Authentication → Users → Add user** (marcando *Auto Confirm User*); el primero será el Administrador.
3. En **Storage** comprueba que aparece la carpeta **facturas** (privada). La crea el script.
4. La opción **Allow new users to sign up** (Authentication → Sign In / Providers) debe seguir desactivada.

## Paso 2: configurar el HTML

En `index.html` busca y completa estas dos líneas (la dirección ya está puesta):

```js
const SUPABASE_URL = 'https://uducvdpewerspqupukfh.supabase.co';
const SUPABASE_ANON_KEY = 'TU_ANON_KEY';   // ← pega aquí la clave
```

## Paso 3: GitHub Pages

1. En tu repositorio, pulsa **Add file → Upload files**, sube `index.html` (sustituyendo el anterior) y pulsa **Commit changes**.
2. Si es la primera vez, ve a **Settings → Pages**, elige **Deploy from a branch** con **main** y **/ (root)**, y pulsa **Save**.
3. La dirección de la app aparece en **Settings → Pages**, en el aviso *"Your site is live at …"*.

## Paso 4: primer uso (como Administrador)

1. En **Maestros y tarifas** da de alta parcelas (con su superficie), cultivos, maquinaria, proveedores, materias activas (con su límite si lo tienen) y productos (con su composición y sus límites). Da de alta también los **trabajadores**, eligiendo *Individual* o *Manijero*.
2. En cada trabajador, máquina o producto pulsa **Editar → Histórico de tarifas** y añade la tarifa con la fecha *vigente desde*. A los manijeros se les pone también el **plus €/día**.
3. Revisa la duración de la peonada en **Maestros → Peonada**.
4. Crea en Supabase un usuario por cada trabajador que vaya a registrar sus faenas. Después, en **Usuarios**, ponle nombre, rol y **el trabajador que le corresponde** (sin esto no puede registrar).
5. Para los supervisores, cambia su rol a **Supervisor** en **Usuarios**.
6. En **Inventario y ajustes**, carga el **inventario inicial** de cada producto, con su precio. Desde ahí, los albaranes y el Diario llevan las existencias.
7. Si tienes campañas en curso, créalas en **Maestros → Campañas**.

## Notas

- Las faenas pendientes aparecen con la etiqueta naranja *Pendiente de validar*. El menú muestra cuántas hay, y se pueden validar de una en una o en bloque.
- **Borrar**: el Supervisor marca "Solicitar borrado" y el Administrador lo revisa en **Solicitudes de borrado**. Un dato en uso (por ejemplo, una parcela con faenas) no se puede borrar: márcalo como inactivo.
- En los informes semanales, las horas de un manijero son horas × personas de su cuadrilla (en el pago semanal, cada día como «personas / horas»). El total en € ya incluye a toda su cuadrilla y el plus diario.
- Un turno nocturno cuenta en el día en que empieza.
- Plan gratuito de Supabase: el proyecto se pausa tras 7 días sin uso y no hay copias de seguridad automáticas. Haz una **copia de seguridad** (Administración → 💾 Copia de seguridad) de vez en cuando, por ejemplo cada semana, y guárdala con su fecha.

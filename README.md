# AgroGestión A70: diario de faenas, compras y existencias (versión 8.0)

Aplicación web (un único `index.html`) alojada en GitHub Pages, con la base de datos en Supabase. Funciona en móvil, tablet y PC.

## Qué incluye

### Versión 8.0
- **Cambios masivos en el Diario** (Administrador y Supervisor): bajo los filtros aparece **«Registros del filtro actual: N»** con una lista **Nueva parcela** + botón **Cambiar parcela** y otra **Nueva faena** + botón **Cambiar faena**, independientes. El cambio se aplica a **todos los registros del filtro actual** (pendientes, validados e importados) tras confirmar el número. Al cambiar de parcela, la campaña y el cultivo se recalculan con los de la nueva parcela. Los importes no cambian.
- **⏮ Ir al inicio / Ir al final ⏭**: saltan a los 100 primeros o a los 100 últimos registros del filtro actual.
- **Último día de campaña desde el Diario**: al guardar un registro con la casilla **🏁 Último día de campaña de esta parcela**:
  - si la parcela tiene una campaña abierta en esa fecha, se cierra ese día;
  - si no tiene, pide cultivo, fecha de inicio (propone el día siguiente al fin de su campaña anterior o su primer registro de ese año) y año (de inicio o siguiente), y la crea ya cerrada;
  - después pregunta si se abre la **siguiente campaña** desde el día siguiente (cultivo y año), o solo se cierra.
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
1. Ejecuta `actualizacion_v8_0.sql`, que no borra datos (o `schema.sql` si empiezas de cero).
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
| `actualizacion_v8_0.sql` | Si ya tienes la v6 o la v7 instalada: aplica todos los cambios hasta la v8.0 **sin borrar nada**. Se puede ejecutar más de una vez |
| `importacion_diario.zip` | Scripts para cargar el diario antiguo (ejecutar después de la actualización) |

Las migraciones de versiones anteriores ya no hacen falta: con `schema.sql` se instala la versión completa.
La app muestra su versión debajo del botón *Entrar* y encima del menú (ahora **v8.0**). Si no la ves actualizada, recarga con Ctrl + F5.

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
- Plan gratuito de Supabase: el proyecto se pausa tras 7 días sin uso y no hay copias de seguridad automáticas. Conviene exportar los informes de vez en cuando.

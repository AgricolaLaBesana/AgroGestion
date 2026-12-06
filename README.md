# AgroGestión A70: registro de faenas agrícolas

Aplicación web (un único `index.html`) alojada en GitHub Pages, con la base de datos en Supabase. Funciona en móvil, tablet y PC.

## Qué incluye

- **Faenas**: fecha, parcela, cultivo, tipo de faena, superficie trabajada, observaciones, y en cada faena varios trabajadores (horas), varias máquinas (horas) y varios productos (cantidad).
- **Costes automáticos**: los calcula la base de datos con la tarifa vigente en la fecha de la faena: €/hora de cada trabajador, €/hora de cada máquina y €/unidad de cada producto.
- **Histórico de tarifas**: si añades una tarifa nueva "desde el 01/04", solo se recalculan las faenas de esa fecha en adelante y las anteriores conservan su coste.
- **Informes** por parcela (con €/ha), cultivo, parcela + cultivo, tipo de faena, mes y trabajador, más el listado de productos aplicados (cuaderno). Se pueden exportar a CSV para Excel.
- **Roles**:
  - **admin**: gestiona maestros, tarifas, usuarios e informes, y puede editar cualquier faena.
  - **encargado**: registra faenas y solo edita o borra las suyas. No ve costes ni tarifas.

## Archivos

| Archivo | Para qué |
|---|---|
| `schema.sql` | Crea tablas, cálculos, seguridad y tipos de faena iniciales en Supabase |
| `index.html` | La aplicación. Hay que poner la URL y la clave de tu proyecto |

---

## Paso 1: Supabase (base de datos)

1. Entra en <https://supabase.com/dashboard> y pulsa **New project**. Elige la región **EU (Frankfurt o París)**, guarda la contraseña de la base de datos y espera a que el proyecto termine de crearse.
2. Ve a **SQL Editor → New query**, pega el contenido completo de `schema.sql` y pulsa **Run**. Debe responder *Success*. Ejecútalo una sola vez.
3. Ve a **Authentication → Users → Add user → Create new user**:
   - Pon tu email y una contraseña, y marca **Auto Confirm User**.
   - **El primer usuario que crees será el administrador.** Los siguientes entrarán como *encargado*.
4. Ve a **Authentication → Sign In / Providers** (o *Settings*) y desactiva **Allow new users to sign up**. Así solo podrán entrar los usuarios que crees tú.
5. Ve a **Project Settings → API** (o *API Keys*) y copia dos datos:
   - **Project URL**, del tipo `https://abcdefgh.supabase.co`.
   - **anon public key** (o *Publishable key*, que empieza por `sb_publishable_…`).

   ⚠️ No uses nunca la clave **service_role / secret**.

## Paso 2: configurar el HTML

Abre `index.html` con un editor de texto (Bloc de notas, VS Code…) y busca estas líneas cerca del principio del bloque `<script>`:

```js
const SUPABASE_URL = 'https://TU-PROYECTO.supabase.co';
const SUPABASE_ANON_KEY = 'TU_ANON_KEY';
```

Sustitúyelas por los datos del paso 1.5 y guarda.

> La clave *anon/publishable* puede ser pública: la seguridad la aplican las reglas RLS de la base de datos, que exigen un usuario identificado y activo.

## Paso 3: GitHub Pages (publicar la web)

1. En GitHub pulsa **New repository**. Pon un nombre (p. ej. `agrogestion`), elige **Public** y créalo.
   - GitHub Pages gratuito necesita un repositorio público. Los datos siguen protegidos, porque están en Supabase con login.
2. Pulsa **Add file → Upload files**, sube `index.html` (y si quieres este `README.md`) y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, luego la rama **main** y la carpeta **/ (root)**, y pulsa **Save**.
4. En 1 o 2 minutos la app estará en `https://TU-USUARIO.github.io/agrogestion/`.
5. (Opcional) En Supabase, en **Authentication → URL Configuration**, pon esa dirección como *Site URL*.

En el móvil, abre la dirección y elige **"Añadir a pantalla de inicio"** para tenerla como una app.

## Paso 4: primer uso

1. Entra con el usuario administrador.
2. En **Maestros y tarifas** da de alta parcelas, cultivos, trabajadores, maquinaria y productos.
3. En cada trabajador, máquina o producto pulsa **Editar → Histórico** y añade su tarifa con la fecha *vigente desde*. Pon una fecha anterior a las primeras faenas que vayas a registrar.
4. Crea los usuarios encargados en Supabase (paso 1.3). Luego, en **Usuarios**, ponles nombre o cámbiales el rol.
5. Registra faenas con el botón **+**.

## Notas

- Si una faena aparece con "⚠ líneas sin tarifa", es porque falta la tarifa de esa fecha para algún trabajador, máquina o producto. Al añadirla, el coste se recalcula solo.
- Los elementos que no quieras usar más márcalos como **inactivos** en vez de borrarlos, así se conserva el histórico.
- Plan gratuito de Supabase: el proyecto se pausa tras 7 días sin actividad y se reactiva desde el panel. Si se usa a diario no ocurre. Supabase hace copias de seguridad diarias solo en los planes de pago; en el gratuito conviene exportar periódicamente (CSV desde *Table Editor* o los informes).
- Para cambiar la contraseña de un usuario: **Supabase → Authentication → Users → … → Reset password** o editar el usuario.

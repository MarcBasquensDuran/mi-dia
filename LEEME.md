# Mi día · guía de instalación paso a paso

App para tu horario del día a día: bloques (una actividad o una rutina de varios pasos), temporizadores encadenados y avisos en Google Calendar. Los datos se guardan solo en tu móvil.

Archivos que hay que subir (los 5, en la misma carpeta):
`index.html`, `sw.js`, `manifest.webmanifest`, `icon-192.png`, `icon-512.png`

---

## 1. Crear el repositorio en GitHub

1. Entra en https://github.com con tu cuenta (la misma de la app del inventario).
2. Arriba a la derecha, pulsa **+** → **New repository**.
3. En **Repository name** escribe: `mi-dia`
4. Marca **Public** (GitHub Pages gratis necesita que sea público; tus datos NO se suben, solo la app vacía).
5. Pulsa **Create repository**.

## 2. Subir los archivos

1. En la página del repositorio nuevo, pulsa el enlace **uploading an existing file**.
2. Arrastra (o elige con **choose your files**) los 5 archivos de la lista de arriba. Este `LEEME.md` también puedes subirlo, no molesta.
3. Abajo, pulsa **Commit changes**.

## 3. Activar GitHub Pages

1. En el repositorio, pulsa **Settings** (rueda dentada, arriba).
2. En el menú de la izquierda, pulsa **Pages**.
3. En **Source** deja **Deploy from a branch**.
4. En **Branch** elige **main** y la carpeta **/ (root)**. Pulsa **Save**.
5. Espera 1–2 minutos y recarga la página. Arriba saldrá: *Your site is live at* `https://marcbasquensduran.github.io/mi-dia/`. Esa es la dirección de la app.

## 4. Preparar Google (una sola vez)

Usa **el mismo proyecto de Google Cloud que ya tienes para el inventario**. Como las dos apps están en `https://marcbasquensduran.github.io`, sirve el mismo ID de cliente.

1. Entra en https://console.cloud.google.com y, arriba a la izquierda, elige el proyecto del inventario.
2. **Activar la API de Calendar** (seguramente ya lo está): menú ☰ → **APIs y servicios** → **Biblioteca** → busca **Google Calendar API** → si pone **Habilitar**, púlsalo; si pone **Gestionar**, ya está.
3. **Comprobar el origen**: menú ☰ → **APIs y servicios** → **Credenciales** → en *ID de clientes OAuth 2.0* abre el de tipo **Aplicación web**. En **Orígenes autorizados de JavaScript** tiene que estar exactamente `https://marcbasquensduran.github.io` (sin `/mi-dia` y sin barra al final). Si ya está, no toques nada. Si no, pulsa **Añadir URI**, pégalo y **Guardar**.
4. En esa misma pantalla, **copia el ID de cliente** (termina en `.apps.googleusercontent.com`).
5. **Usuario de prueba**: menú ☰ → **Google Auth Platform** (en versiones antiguas: *Pantalla de consentimiento de OAuth*) → **Público** → en **Usuarios de prueba** debe estar tu cuenta de Gmail. Si no, **Add users** → tu correo → **Guardar**.

## 5. Instalar la app en el móvil

1. En el móvil Android, abre **Chrome** y ve a `https://marcbasquensduran.github.io/mi-dia/`.
2. Pulsa el menú **⋮** (arriba a la derecha) → **Instalar aplicación** (o **Añadir a pantalla de inicio** → **Instalar**).
3. Ya tienes el icono «Mi día» en la pantalla de inicio. Ábrela siempre desde ahí.

## 6. Conectar Google Calendar dentro de la app

1. Abre Mi día → pestaña **Ajustes** → apartado **Google Calendar**.
2. Pega el ID de cliente en **ID de cliente de Google** y toca fuera del cuadro para que se guarde.
3. Elige el **Aviso por defecto** (por ejemplo, *Al empezar*).
4. Pulsa **Conectar y sincronizar**.
5. Elige tu cuenta de Google. Saldrá *«Google no ha verificado esta aplicación»*: pulsa **Continuar** (es tu propia app). Marca el permiso de **Calendar** y pulsa **Continuar**.
6. La app crea un calendario nuevo llamado **«Mi día»** con todos tus bloques.

## 7. Que los avisos suenen en el móvil

1. Abre la app **Google Calendar** → menú ☰ → baja hasta tu cuenta y comprueba que **Mi día** tiene la casilla marcada.
2. Si no aparece: ☰ → **Ajustes** → tu cuenta → **Mi día** → activa **Sincronizar**.
3. En ese mismo sitio (**Ajustes → Mi día**), entra en **Notificaciones** y comprueba que están activadas.
4. En **Ajustes del móvil → Aplicaciones → Calendar → Notificaciones**, que estén permitidas.

---

## Cómo se usa

- **Bloques** → botón **+**: nombre, hora de inicio, pasos con sus minutos, días que se repite y aviso. Un bloque con un solo paso es una actividad simple («Ejercicio 20 min»); con varios pasos es una rutina.
- **Hoy**: arriba sale lo que toca ahora o lo siguiente. **▶ Empezar** abre el temporizador: cuando suena, pasa solo al siguiente paso. El círculo de cada fila marca el bloque como hecho.
- **Semana**: vista de los 7 días; toca un día para abrirlo.
- Cada vez que cambies bloques, sale un aviso **Sincronizar** para pasar los cambios a Google Calendar (si ya has sincronizado en esa sesión, se hace solo).
- **Pasar a otra hora…** (en el detalle de un bloque): lo mueve solo ese día.

## Cosas que conviene saber

- **El temporizador necesita la app abierta.** La app mantiene la pantalla encendida mientras corre. Si apagas la pantalla, Android puede dormirla y el pitido llegará tarde. Los avisos de **inicio** de cada bloque no tienen este problema: los da Google Calendar.
- **Copias de seguridad**: la app guarda sola una copia al día (14 días) en el propio móvil. De vez en cuando pulsa **Ajustes → Descargar copia (.json)** y guárdala en Drive: si borras los datos del navegador o cambias de móvil, con ese archivo lo recuperas todo (**Restaurar desde una copia…**).
- **Google pide permiso de nuevo** de vez en cuando (el acceso dura una hora). Es normal: vuelve a aceptar.
- **Actualizar la app**: sube los archivos nuevos al repositorio (sustituyendo los viejos) y cierra y vuelve a abrir la app dos veces.

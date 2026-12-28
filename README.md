# MIND v0.6 · PWA
Aplicación de entrenamiento mental para concentración, calma y claridad.

## Publicación en GitHub Pages
1. Crea un repositorio llamado `mind` en la cuenta que alojará la app.
2. Descomprime este ZIP y sube **todos los archivos** de la carpeta a la raíz del repositorio (incluido `.nojekyll`).
3. En Settings > Pages, elige Deploy from a branch, rama main y carpeta /(root). Guarda.
4. En Custom domain, escribe `mind.javiergarias.es` y guarda. GitHub creará CNAME si publica desde rama.
5. En el DNS de IONOS, añade CNAME para `mind` apuntando a `jgarcia3.github.io`, si esa es tu cuenta. Sin protocolo ni ruta.
6. Cuando GitHub valide DNS y emita el certificado, activa Enforce HTTPS.

## Uso e instalación
Abre el dominio en Chrome para Android. En el menú selecciona Instalar aplicación o Añadir a pantalla de inicio, si está disponible. Visita MIND una vez con conexión para que se guarden los recursos para uso sin conexión.

## Privacidad y limitaciones
El historial se guarda en el navegador de cada dispositivo y no se sincroniza. No se conserva automáticamente el historial de un archivo HTML local o de otro dominio.
La música e imágenes incorporadas funcionan sin conexión una vez almacenadas. Spotify requiere conexión y puede limitar la reproducción según la cuenta y el navegador. Sus controles son independientes de MIND. Los datos no se envían a GitHub.
No es una herramienta médica.

## Actualización 0.5
Sustituye los archivos anteriores conservando el CNAME que GitHub creó. No desinstales la PWA: el historial y los ajustes se mantienen en el mismo dominio y dispositivo. Si todavía aparece la versión anterior, vuelve a abrir con conexión y cierra y abre la aplicación.

## Actualización 0.6
Mind Check recomienda una sesión complementaria o permite ajustar la duración del día pendiente de Journey. No altera el itinerario ni borra registros. Mind Sound incluye seis ambientes integrados, más silencio, audio local y Spotify. La selección de audio se mantiene en el dispositivo. Para actualizar, reemplaza los archivos conservando el CNAME.

# MIND v0.8 · PWA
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
El historial se guarda localmente y, al vincular Mi cuenta, se sincroniza mediante Supabase. Si vienes de un HTML local u otro dominio, exporta la copia allí e impórtala desde Mi cuenta en el dominio publicado.
La música e imágenes incorporadas funcionan sin conexión una vez almacenadas. Spotify requiere conexión y puede limitar la reproducción según la cuenta y el navegador. Sus controles son independientes de MIND. Los datos no se envían a GitHub. Si activas Mi cuenta, los datos de práctica y preferencias se guardan en la tabla de Supabase asociada a tu usuario.
No es una herramienta médica.

## Actualización 0.5
Sustituye los archivos anteriores conservando el CNAME que GitHub creó. No desinstales la PWA: el historial y los ajustes se mantienen en el mismo dominio y dispositivo. Si todavía aparece la versión anterior, vuelve a abrir con conexión y cierra y abre la aplicación.

## Actualización 0.6
Mind Check recomienda una sesión complementaria o permite ajustar la duración del día pendiente de Journey. No altera el itinerario ni borra registros. Mind Sound incluye seis ambientes integrados, más silencio, audio local y Spotify. La selección de audio local se mantiene en el dispositivo; las preferencias de ambientes integrados se sincronizan al vincular la cuenta. Para actualizar, reemplaza los archivos conservando el CNAME.

## Actualización 0.7
Aviso de finalización (activado por defecto) con volumen propio y prueba de sonido. Campanadas intermedias automáticas (un toque cada minuto en Atención focalizada y Deep Focus), desactivables o configurables cada 1, 2 o 5 minutos. Comparativa de las siete técnicas con objetivos, anclajes, usos y beneficios orientativos. La guía de uso incluye manual de secciones, posturas, 16 preguntas frecuentes y 20 términos de glosario. Opción de mantener la pantalla encendida durante la práctica si el navegador es compatible. El sistema operativo puede suspender aplicaciones en segundo plano y demorar los avisos. Actualiza conservando el CNAME y sin borrar datos.

## Mi cuenta · Sincronización 0.8
En https://mind.javiergarias.es/, abre Mi cuenta, escribe tu correo, confirma el enlace y pulsa Vincular y sincronizar. Usa el mismo correo en cada dispositivo. La sincronización emplea la tabla public.mind_sync y permisos RLS configurados en Supabase. Se conservan las sesiones y progreso locales; las preferencias modificadas se combinan por fecha. Funciona sin conexión y reintenta al recuperar Internet. Mantén tu archivo CNAME si ya está en GitHub. No se requieren claves privadas. El HTML local permite práctica y exportación/importación; la autenticación se realiza en el dominio publicado.

## Actualización 0.9 · Avisos al reloj
Los avisos de Android se configuran antes de cualquier práctica o desde Mind Sound → Configurar avisos y reloj. Activación opcional, inicio, final e intervalos de 1, 2 o 5 minutos (o automático). Independientes de las campanadas sonoras. Pulsa Probar notificación en el reloj y permite las notificaciones. En Mi Fitness, abre Dispositivo → Notificaciones y llamadas → Notificaciones de la aplicación, autoriza MIND o Chrome y comprueba la conexión al reloj. Estas preferencias son locales de cada móvil, sin cambios en Supabase ni en el progreso guardado. Android y Mi Fitness controlan la vibración y el sonido; el envío con pantalla bloqueada no se garantiza. El HTML local no emite avisos al reloj: abre la PWA publicada con HTTPS y visita con conexión la primera vez para instalar el service worker. Conserva CNAME al actualizar.

## Actualización 0.9.1
Doble aviso de finalización al reloj, activado por defecto cuando los avisos al reloj y el aviso final están activos. Genera dos notificaciones distintas separadas aproximadamente 1,1 segundos; no duplica el sonido final. Nueva opción Probar aviso final. Mi Fitness decide la vibración y puede agrupar los avisos; pantalla bloqueada y teléfono apagado no garantizan la entrega. No cambia Supabase.

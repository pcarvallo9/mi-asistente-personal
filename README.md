# Mi Asistente Personal — prototipo inicial

## Qué incluye
- Bitácora central con clasificación básica por área.
- Seis áreas: proyecto personal, gimnasio, trabajo, relación, relajación y finanzas.
- Tareas con fecha y estado.
- Registro de ingresos y gastos en CLP.
- Respaldo e importación de datos JSON.
- PWA instalable y caché offline una vez publicada en HTTPS.

## Limitaciones importantes
Esta primera versión es un prototipo local: NO incluye IA generativa, cuenta de usuario, sincronización en nube, notificaciones push ni conexión con ChatGPT. La sección Asistente usa reglas sencillas para clasificar mensajes. Los datos se guardan en el almacenamiento del navegador de este dispositivo; borrar los datos del navegador puede eliminarlos. Exporta respaldos con frecuencia.

## Cómo publicarla gratis
1. Crea una cuenta en GitHub.
2. Crea un repositorio público nuevo.
3. Sube todos los archivos de esta carpeta a la raíz del repositorio.
4. En Settings → Pages, elige Deploy from a branch, selecciona `main` y `/root`.
5. Espera la publicación. Abre la URL `https://TU-USUARIO.github.io/TU-REPOSITORIO/` en Chrome Android.
6. Menú ⋮ → Instalar aplicación / Añadir a pantalla de inicio.

También puedes usar Netlify Drop para publicar la carpeta, si está disponible para tu cuenta.

## Próximas mejoras necesarias
Para convertirlo en el asistente con IA que solicitaste:
- Backend seguro que conecte un modelo de IA (no poner claves API en el navegador).
- Base de datos y autenticación para sincronizar entre dispositivos.
- Notificaciones push y calendario.
- Política de privacidad y controles de exportación/eliminación.

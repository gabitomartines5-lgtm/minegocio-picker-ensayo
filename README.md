# MI NEGOCIO · Página de confirmación de hoja (ENSAYO)

Página estática que abre **Google Picker** para que el dueño de un negocio confirme su propia hoja de MI NEGOCIO.
Así la app Android, con el permiso no sensible `drive.file`, solo puede usar esa hoja.

- Entorno: **ensayo** (proyecto Google Cloud `mi-negocio-android-ensayo`). No es producción.
- No contiene código de la app, datos de negocios, credenciales ni claves privadas.
- `config.js` solo tiene identificadores públicos (ID de cliente web, clave de API restringida a Picker y a este sitio, número de proyecto).
- No guarda nada: el token de Google vive solo en la memoria de la pestaña.

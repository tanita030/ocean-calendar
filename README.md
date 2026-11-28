# Convención de Xoxitos 🐚

Web app marina para Aitana, Inés y Fiona, hecha con HTML, CSS y JavaScript para móviles. Los dibujos están en `assets/`; no hay que instalar dependencias.

## Publicarla en GitHub Pages

1. Crea un repositorio en GitHub y sube `index.html`, `README.md`, `firebase-config.js` y la carpeta completa `assets/` a la raíz.
2. En **Settings → Pages**, elige **Deploy from a branch**, selecciona `main` y la carpeta `/ (root)`.
3. Comparte con Inés y Fiona el enlace HTTPS que GitHub Pages muestra ahí.

## Activar sincronización automática y gratuita

La app puede sincronizar las peceras y la agenda en tiempo real con Firebase. El código y las reglas quedan preparados, pero hace falta conectar un proyecto Firebase vuestro; no se puede activar sin sus datos de configuración. Para este uso pequeño, el plan gratuito Spark debería bastar dentro de sus cuotas actuales. No hace falta activar facturación ni el plan Blaze.

1. En [Firebase Console](https://console.firebase.google.com/), crea un proyecto y añade una app web. Copia la configuración web que te muestra Firebase en `firebase-config.js`, reemplazando `PEGA_apiKey`, `PEGA_authDomain`, `PEGA_projectId` y `PEGA_appId`.
2. En **Authentication → Sign-in method**, activa **Google**.
3. En **Authentication → Settings → Authorized domains**, añade el dominio de GitHub Pages de la web (por ejemplo, `aitana.github.io`).
4. Crea una base de datos en **Firestore Database**. En **Rules**, pega el contenido de `firestore.rules` y reemplaza `INES_GOOGLE_EMAIL`, `FIONA_GOOGLE_EMAIL` y `AITANA_GOOGLE_EMAIL` por las cuentas Google de cada una.
5. Escribe esos mismos tres correos en `allowedEmails` dentro de `firebase-config.js`, cada uno junto al perfil correspondiente. No cambies las claves `ines`, `fiona` y `aitana`.
6. Publica también `firebase-config.js` en GitHub Pages. Cada una abre la web, pulsa ☁️ e inicia sesión con la cuenta Google que corresponde a su perfil. Si ya tenéis progreso guardado en un móvil, la primera conexión de cada una debe hacerse desde ese dispositivo para subir su pecera y disponibilidad existentes.

Con la sesión iniciada, podéis ver los tres perfiles y los cambios aparecen en los demás móviles automáticamente. Cada cuenta solo puede modificar su propio perfil; las otras peceras y disponibilidades se muestran en modo de solo lectura. Sin sesión, la app sigue funcionando en modo local.

**Privacidad:** la configuración web de Firebase no es un secreto y debe estar en la web. Como el sitio es público, los correos que pongáis en `firebase-config.js` también serán visibles en el código público. Las reglas de Firestore limitan el acceso a esas tres cuentas; no subas nunca claves de cuenta de servicio ni archivos JSON privados de Firebase.

## Cómo usarla

- Cada una se identifica con su nombre, elige entre 24 criaturas marinas y supera tres preguntas de oceanografía; solo entonces se desbloquean las peceras, la agenda y el catálogo de tests.
- El botón **?** abre los tests opcionales de otras criaturas.
- En la pecera se pueden arrastrar, girar, redimensionar y cambiar de capa los objetos; también alimentar a los peces y limpiar el agua.
- El calendario permite marcar disponibilidad por día y momento del día.
- **Crear videollamada** abre Google Meet.

Si la nube aún no está configurada, los datos se guardan en el navegador de cada móvil. Los enlaces **Compartir** siguen disponibles para enviar una instantánea manual.

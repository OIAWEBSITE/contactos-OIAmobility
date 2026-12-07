# Contactos de Movilidad Académica — versión 4

Prototipo estático para GitHub Pages.

## Publicación
Sube **index.html, styles.css, script.js y la carpeta assets/** juntos a la raíz del repositorio. En Settings → Pages selecciona Deploy from a branch, `main` y `/ (root)`.

## Cambios de esta versión
- Logo entregado por el equipo, imagen completa a proporción natural (`width:auto` / `height:auto` con límite de ancho).
- Banner grande y CTA «Encontrar mi contacto» eliminados.
- Eliminadas del selector «Orientación general» y «Cooperación».
- Nuevo enlace «¿Estás buscando a alguien más?» al directorio «Sobre nosotros» de Uniandes.
- Nicole: Teams usa `oiaoutgoing2@uniandes.edu.co`, Outlook usa `oiaoutgoing@uniandes.edu.co`. El usuario Teams de Nicole **no se muestra en la interfaz**.
- Se conserva la elección de subproceso y los mensajes predefinidos.

## Verificaciones antes de producción
- Validar las direcciones de Teams, la política Microsoft 365 y las responsabilidades actualizadas. Los enlaces abren borradores; nunca envían mensajes automáticamente.
- Confirmar que el logo proporcionado está autorizado para publicación institucional.
- El código es una demostración independiente, pendiente de integración en Drupal.


## V5 — Corrección de cabecera
El logo ahora tiene fondo transparente PNG y se integra en el fondo blanco de la cabecera sin rectángulo gris. Se mantiene su relación de aspecto. Reemplaza todos los archivos, incluida la carpeta assets, y elimina la imagen antigua si existe.

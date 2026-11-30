# SKINLAB PRO · Versión 2.0 visual/PWA

Esta actualización conserva las funciones existentes y la misma clave de almacenamiento local `skinlabpro_v1`, para no borrar los datos guardados en ese navegador.

## Cambios
- Identidad editorial de lujo: marfil, beige, champagne y café.
- Símbolo botánico + nombre SKINLAB PRO.
- Navegación móvil prioriza Inicio, Clientes, Evaluación, Tratamientos e Informes.
- Iconos PWA 192 y 512 px en la raíz, con rutas corregidas en el manifiesto.
- Service worker actualizado con caché versionada y limpieza de caché antigua.

## Cómo actualizar GitHub
1. Abre el repositorio `skinlab-pro`.
2. Entra en Add file → Upload files.
3. Sube y reemplaza `index.html`, `manifest.webmanifest`, `sw.js`, `icon-192.png` y `icon-512.png` en la raíz.
4. Confirma los cambios en la rama `principal`.
5. Espera a que GitHub Pages termine el despliegue.
6. En Chrome Android, abre la web, entra en Configuración del sitio y borra datos/caché del sitio si sigue mostrando la versión anterior; luego recarga.

## Limitaciones importantes
La app sigue guardando registros en `localStorage` del dispositivo/navegador. No tiene inicio de sesión, sincronización en la nube ni almacenamiento seguro. No ingresar datos reales ni fotografías de clientas hasta implementar autenticación, permisos, base de datos y políticas de privacidad adecuadas.

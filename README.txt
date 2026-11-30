# SKINLAB PRO — primera versión funcional

## Contenido
- `index.html`: aplicación web responsive.
- `manifest.webmanifest`: configuración de instalación como PWA.
- `sw.js`: caché básica para uso offline después de la primera carga.

## Cómo probar
1. Descomprime el ZIP.
2. Abre `index.html` en un navegador moderno para probar la aplicación.
3. Para instalarla como PWA en Android y habilitar el modo offline, publícala primero en un hosting HTTPS y ábrela en Chrome; luego usa el menú del navegador > Instalar aplicación / Añadir a pantalla de inicio.

## Funciones incluidas
- Clientes: crear, editar, buscar, consultar y eliminar.
- Evaluaciones cutáneas.
- Registro de tratamientos.
- Protocolos editables.
- Biblioteca inicial de ingredientes y entradas personalizadas.
- Rutinas AM/PM con impresión/guardar como PDF.
- Agenda de controles.
- Exportación e importación de respaldo JSON.
- Configuración de datos profesionales.
- Diseño adaptable a celular y computador.

## Limitaciones importantes
Esta es una versión inicial local, no un SaaS de producción. Los datos se guardan en `localStorage` del navegador y no se sincronizan entre dispositivos, no tienen autenticación ni respaldo automático y no están protegidos como datos clínicos. No ingresar datos reales, fotografías ni antecedentes sensibles de clientas. Para uso profesional real se requiere backend, autenticación, base de datos, almacenamiento privado, controles de acceso por profesional, consentimiento, auditoría y copias de seguridad.

La PWA requiere publicación mediante HTTPS para instalarse correctamente. El cobro de suscripciones y los roles multiusuario no están implementados.

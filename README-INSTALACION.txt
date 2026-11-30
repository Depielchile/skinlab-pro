# SKINLAB PRO — PWA v1.1

## Instalar en Android sin Play Store
La app debe estar servida desde una dirección HTTPS para que Chrome permita instalarla como PWA. Abrir un archivo HTML directamente desde Descargas no basta.

### Publicación gratuita de prueba con GitHub Pages
1. Crear/iniciar sesión en GitHub.
2. Crear un repositorio nuevo llamado `skinlab-pro` y dejarlo público (GitHub Pages gratuito normalmente requiere repositorio público en cuentas gratuitas).
3. Subir el contenido de esta carpeta al nivel principal del repositorio: `index.html`, `manifest.webmanifest`, `sw.js` y la carpeta `icons`.
4. En Settings > Pages, elegir Deploy from a branch, rama `main`, carpeta `/root`, y guardar.
5. Esperar a que GitHub Pages entregue una dirección `https://...`.
6. Abrir esa dirección en Chrome en el Samsung.
7. Menú ⋮ > Instalar aplicación o Añadir a pantalla de inicio.

No es necesario publicarla en Google Play. GitHub Pages aloja los archivos públicamente, pero los datos que la app guarda en el navegador siguen estando en el dispositivo.

## Importante: alcance y privacidad
Esta versión guarda los datos en localStorage del navegador. No sincroniza celular y computador, no tiene inicio de sesión, backend ni almacenamiento seguro de fotografías. No introducir datos reales, fotografías ni antecedentes personales de clientas. Usa datos ficticios mientras desarrollamos el backend seguro.

## Copia de seguridad
Dentro de la app: Informes > Descargar copia de seguridad. Conserva el JSON en un lugar privado. La importación reemplaza los datos locales actuales, por lo que conviene exportar antes de importar.

## Qué incluye
- Diseño adaptable a celular y computador.
- Manifest con iconos de 192 y 512 px.
- Service worker y caché básica.
- Funciones locales de clientes, evaluaciones, tratamientos, protocolos, ingredientes, rutinas, agenda y exportación/importación.

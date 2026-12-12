# AO3 Reader

Lector web local para leer historias de Archive of Our Own (AO3) a partir de archivos HTML descargados. Es una aplicación estática y no necesita instalar dependencias.

## Uso

1. Descarga desde AO3 la historia que quieras leer en formato HTML.
2. Abre AO3 Reader desde su sitio publicado o sírvelo localmente.
3. Pulsa **Abrir HTML AO3** y selecciona el archivo `.html` o `.htm`.
4. Cambia de capítulo con los controles de navegación o el selector de capítulos.

Para servirlo localmente, desde esta carpeta ejecuta:

```bash
python -m http.server 8000
```

Después abre <http://localhost:8000> en el navegador. Servir la aplicación desde `localhost` o mediante HTTPS también permite que funcione su service worker instalable.

## Funciones

- Lectura de historias AO3 descargadas, con navegación entre capítulos.
- Historial de historias recientes y restauración del progreso de lectura.
- Temas claro, oscuro y sepia; selección de fuente y tamaño de letra.
- Modo de lectura sin distracciones.
- Exportación e importación de respaldos JSON para transferir progreso, historial y preferencias.
- Interfaz adaptable a dispositivos móviles e instalación como aplicación web progresiva (PWA) en navegadores compatibles.

## Privacidad y respaldos

Las historias se cargan desde archivos seleccionados en el dispositivo; AO3 Reader no requiere una cuenta ni envía el contenido a un servidor. El progreso, el historial y las preferencias se guardan en el almacenamiento local del navegador y pueden perderse si se borran sus datos. Usa **Exportar JSON** para crear un respaldo y **Importar JSON** para restaurarlo.

## Archivos principales

- `index.html`: interfaz, lector y lógica de la aplicación.
- `manifest.webmanifest`: metadatos de instalación de la PWA.
- `sw.js`: caché de los recursos de la aplicación para uso sin conexión.
- `icon-192.png` y `icon-512.png`: iconos de la aplicación.

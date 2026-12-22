# ValidadorLoteriaNavidad

Página para comprobar décimos y participaciones de la Lotería de Navidad. Aplicación personal, no oficial y sin relación con Loterías y Apuestas del Estado.

- Lee varios décimos en una foto por su código de barras. Las fotos se procesan en el dispositivo y no se guardan ni se envían.
- El listado se guarda solo en la memoria del navegador. No hay servidor, cuentas ni estadísticas.
- Los premios se consultan en el servicio público de resultados de laSexta (no oficial). La referencia válida es siempre la lista oficial.

## Estructura

- `index.html`: la aplicación completa.
- `ocr/`: lector de texto de reserva; solo se descarga si no se lee el código de barras.
- `imagenes/` y `manifest.json`: icono y datos para la pantalla de inicio.

## Publicación

Contenido estático desde la raíz de `main` con GitHub Pages.

## Componentes de terceros

`ocr/` contiene, comprimidos, tesseract.js 7.0.0 y tesseract.js-core 6.1.2 (Apache-2.0, ver `ocr/LICENSE-tesseract.md`) y los datos de idioma @tesseract.js-data/eng 1.0.0 (MIT).

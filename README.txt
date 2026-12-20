MangaVoice AI v0.2 — actualización experimental

INSTALACIÓN
1. Descomprime el ZIP.
2. En tu repositorio GitHub mangavoice-ai, abre Code > Add file > Upload files.
3. Sube TODOS los archivos de esta carpeta y confirma el cambio (Commit changes). Acepta reemplazar index.html y sw.js si GitHub lo pregunta.
4. Espera a que GitHub Pages actualice la web. En Safari, recarga la página. Si sigue apareciendo la versión anterior, cierra la pestaña y vuelve a abrirla; el service worker puede tardar en actualizarse.

CAMBIOS
- Analiza todas las páginas del PDF en una sola operación y conserva resultados durante la sesión.
- Agrupa palabras OCR en fragmentos seleccionables sobre la página.
- Permite corregir texto, clasificar fragmentos y excluir lo que no se debe leer.
- Selección de fragmento y lectura de uno o de todos los incluidos.
- Resaltado progresivo del texto durante la voz.

LIMITACIONES IMPORTANTES
Es un prototipo local. La agrupación OCR no detecta de forma fiable los contornos reales de las viñetas ni el orden de lectura japonés. La clasificación es heurística, no un modelo de IA visual. Las voces son las disponibles en iPadOS/Safari; no clona actores y la calidad depende del sistema. El resaltado es aproximado si Safari no emite eventos de palabra. Se requiere Internet para descargar PDF.js, Tesseract y los datos OCR. El PDF se procesa en el navegador y no se envía al servidor.

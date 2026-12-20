MangaVoice AI v0.3 — actualización experimental para manga escaneado

INSTALACIÓN EN GITHUB PAGES
1. Descomprime este ZIP.
2. En el repositorio de GitHub donde publicaste MangaVoice AI, abre Code > Add file > Upload files.
3. Sube el contenido de esta carpeta, sustituyendo index.html y sw.js y conservando los iconos y manifest.
4. Confirma los cambios (Commit changes) y espera a que GitHub Pages publique la actualización.
5. En Safari, cierra la aplicación/PWA y vuelve a abrirla. Si no cambia, recarga la página; el service worker ahora usa caché v03.

CAMBIOS DE ESTA VERSIÓN
- OCR en dos pasadas: reconocimiento normal y, en páginas con pocos resultados o confianza media baja, segundo intento con contraste reforzado.
- Detecciones combinadas y deduplicadas usando posición y texto.
- Recuadros normalizados: se adaptan al tamaño de visualización de la página.
- Fragmentos agrupados por proximidad espacial; confianza aproximada visible y recuadros rojos para resultados dudosos.
- Análisis secuencial de todo el PDF, cancelación segura entre páginas y progreso.
- Guarda resultados por página en IndexedDB para recuperar el trabajo al volver a importar el mismo PDF en el mismo navegador/dispositivo.
- Clasificación separada para onomatopeyas japonesas y españolas. Las japonesas se detectan si el OCR reconoce sus caracteres; por defecto quedan silenciadas y se pueden incluir activando el ajuste.
- Correcciones e inclusión/exclusión se guardan localmente.
- Resaltado con eventos de palabra de SpeechSynthesis cuando Safari los proporciona; si no, se muestra un avance estimado y se informa.

LIMITACIONES IMPORTANTES
- Esta versión sigue usando Tesseract generalista (español e inglés), no un detector neuronal especializado en manga. La segunda pasada de contraste puede recuperar algunos caracteres, pero no garantiza reconocer letras decorativas, texto curvado, manuscrito, japonés o sonidos integrados en dibujos.
- La etiqueta de confianza procede del OCR y no es una probabilidad calibrada de que el texto sea correcto.
- La agrupación espacial aproxima fragmentos; no detecta contornos reales de bocadillos ni viñetas y no resuelve de forma fiable todos los órdenes de lectura.
- El OCR procesa páginas una a una y limita el tamaño de renderizado para reducir el uso de memoria. Un PDF de muchas páginas puede tardar bastante. Mantén Safari abierto mientras analiza.
- Los resultados se guardan en el almacenamiento del navegador. Borrar datos del sitio o usar otro navegador/dispositivo elimina o no comparte esa caché.
- Se necesita Internet para cargar PDF.js, Tesseract y los datos de idioma. El PDF y las páginas se procesan localmente en el navegador; no se suben a un servidor de OCR.
- El resaltado palabra a palabra depende de iPadOS/Safari y de la voz elegida; no se puede garantizar sincronización exacta en todos los dispositivos.

PRUEBA RECOMENDADA
Importa el PDF Davy Back Fight y analiza primero 5-10 páginas. Revisa especialmente las páginas con onomatopeyas grandes, texto japonés y bocadillos pequeños. Compara los resultados con la página original y corrige los fragmentos dudosos antes de leer el libro completo.

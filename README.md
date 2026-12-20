# conversor-ocr
Convierte pdf ó imágenes en texto editable l
Conversor OCR de PDF - version independiente

Funciona 100% en el navegador, sin servidores ni APIs externas.
Los navegadores no permiten ejecutar los "workers" del OCR abriendo index.html
con doble clic (file://), asi que hay que servir la carpeta por http:

  Opcion rapida en tu ordenador (con Python instalado):
    cd conversor-ocr
    python3 -m http.server 8000
    -> abre http://localhost:8000

  O sube la carpeta tal cual a cualquier hosting estatico gratuito
  (GitHub Pages, Netlify, Cloudflare Pages...).

Librerias incluidas (codigo abierto): Tesseract.js 5.1.1 (Apache-2.0),
pdf.js 3.11.174 (Apache-2.0), pdf-lib 1.17.1 (MIT), docx 8.5.0 (MIT).
Modelos de idioma: espanol, portugues, ingles y frances (tessdata best_int).

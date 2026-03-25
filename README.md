# Safari repro: pdfjs legacy build getTextContent()

## Feature

- Import `pdfjs-dist@5.5.207/legacy/build/pdf.mjs`,`pdf.worker.mjs` from CDN.
- PDF bundled.
- execute `PDFPageProxy.getTextContent()` to the first page.
- Shows `items.length` when succeeded.
- Shows errors when failed on page and console.

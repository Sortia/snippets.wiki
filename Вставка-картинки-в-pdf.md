*Нужно брать pdf-lib а не @pdf-lib/core и с SVG не работает, а так норм пример*
```js
const { PDFDocument, rgb } = require('@pdf-lib/core');
const fs = require('fs');

// Чтение существующего PDF-файла
const readFile = fs.readFileSync('existing.pdf');
const pdfDoc = await PDFDocument.load(readFile);

// Выбор страницы, на которую вы хотите вставить SVG (нумерация страниц обычно начинается с 0)
const pageNumber = 0;
const page = pdfDoc.getPages()[pageNumber];

// SVG из буфера (Buffer)
const svgBuffer = fs.readFileSync('path/to/your/svg/file.svg'); // Путь к вашему SVG-файлу

// Конвертация SVG из буфера в строку
const svgContent = svgBuffer.toString('utf-8');

// Координаты, в которые вы хотите поместить SVG на страницу
const x = 50;
const y = 400;

// Вставка SVG на страницу PDF
const svgImage = await pdfDoc.embedSvg(svgContent);
page.drawSvgPath(svgImage, {
  x,
  y,
  colorRgb: rgb(0, 0, 0), // Цвет SVG-изображения
});

// Сохранение изменений в PDF-файле
const modifiedPdfBytes = await pdfDoc.save();
fs.writeFileSync('output.pdf', modifiedPdfBytes);
```
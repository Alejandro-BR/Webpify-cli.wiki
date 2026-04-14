# Webpify

**Webpify** es una herramienta de terminal escrita en Node.js que convierte tus imágenes PNG, JPG, HEIC y HEIF a **WebP**, un formato moderno que reduce el tamaño del archivo preservando la calidad visual, ideal para el rendimiento web.

[![npm version](https://img.shields.io/npm/v/webpify-cli)](https://www.npmjs.com/package/webpify-cli)
[![npm downloads](https://img.shields.io/npm/dt/webpify-cli)](https://www.npmjs.com/package/webpify-cli)
[![license](https://img.shields.io/npm/l/webpify-cli)](https://github.com/Alejandro-BR/Webpify-cli/blob/main/LICENCE)


## 👁️ Vista Previa

![Webpify CLI](https://raw.githubusercontent.com/Alejandro-BR/Webpify-cli/main/doc/img/img.png)


## 📷 Comparación Visual

El siguiente ejemplo muestra el impacto real de convertir una imagen con Webpify usando la biblioteca [Sharp](https://github.com/lovell/sharp):

<table>
  <tr>
    <th>Original (JPG)</th>
    <th>Convertido (WebP)</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Alejandro-BR/Webpify-cli/main/doc/img/demo.jpg" width="300" alt="Original JPG"></td>
    <td><img src="https://raw.githubusercontent.com/Alejandro-BR/Webpify-cli/main/doc/img/demo.webp" width="300" alt="Convertido WebP"></td>
  </tr>
  <tr>
    <td><b>Tamaño:</b> 465 KB</td>
    <td><b>Tamaño:</b> 200 KB</td>
  </tr>
</table>

WebP reduce el tamaño de las imágenes hasta en un 70% sin pérdida apreciable de calidad, mejorando la velocidad de carga de tus proyectos web.


## 📁 Formatos Compatibles

| Formato de entrada | Formato de salida |
|---|---|
| PNG | WebP |
| JPG / JPEG | WebP |
| HEIC | JPG (intermedio) → WebP |
| HEIF | JPG (intermedio) → WebP |

Los formatos HEIC y HEIF se convierten primero a JPG como paso intermedio antes de generar el archivo WebP final.


## ⚙️ Cómo Funciona la Optimización

Webpify utiliza [Sharp](https://github.com/lovell/sharp), una biblioteca de procesamiento de imágenes para Node.js de alto rendimiento construida sobre [libvips](https://libvips.github.io/libvips/). Sharp se encarga de la codificación de cada imagen al formato WebP.

La conversión aplica compresión con pérdida en un nivel mínimo perceptible, lo que significa que el archivo resultante es significativamente más ligero manteniendo una calidad visual idéntica al original. Esto hace que Webpify sea adecuado para optimizar recursos web sin comprometer la calidad percibida de las imágenes.

WebP está soportado de forma nativa por todos los navegadores modernos y es el formato recomendado para imágenes web por Google.


## 🔗 Enlaces

- [npm](https://www.npmjs.com/package/webpify-cli)
- [GitHub](https://github.com/Alejandro-BR/Webpify-cli)
- [Docker Hub](https://hub.docker.com/r/alejandrobr/webpify)

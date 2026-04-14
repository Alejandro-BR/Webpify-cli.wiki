# Webpify

**Webpify** is a terminal tool written in Node.js that converts your PNG, JPG, HEIC, and HEIF images to **WebP**, a modern format that reduces file size while preserving visual quality, ideal for web performance.

[![npm version](https://img.shields.io/npm/v/webpify-cli)](https://www.npmjs.com/package/webpify-cli)
[![npm downloads](https://img.shields.io/npm/dt/webpify-cli)](https://www.npmjs.com/package/webpify-cli)
[![license](https://img.shields.io/npm/l/webpify-cli)](https://github.com/Alejandro-BR/Webpify-cli/blob/main/LICENCE)

## 👁️ Preview

![Webpify CLI](https://raw.githubusercontent.com/Alejandro-BR/Webpify-cli/main/doc/img/img.png)

## 📷 Visual Comparison

The following example shows the real impact of converting an image with Webpify using the [Sharp](https://github.com/lovell/sharp) library:

<table>
  <tr>
    <th>Original (JPG)</th>
    <th>Converted (WebP)</th>
  </tr>
  <tr>
    <td><img src="https://raw.githubusercontent.com/Alejandro-BR/Webpify-cli/main/doc/img/demo.jpg" width="300" alt="Original JPG"></td>
    <td><img src="https://raw.githubusercontent.com/Alejandro-BR/Webpify-cli/main/doc/img/demo.webp" width="300" alt="Converted WebP"></td>
  </tr>
  <tr>
    <td><b>Size:</b> 465 KB</td>
    <td><b>Size:</b> 200 KB</td>
  </tr>
</table>

WebP reduces image size by up to 70% without noticeable quality loss, improving loading speeds for your web projects.

## 📁 Supported Formats

| Input Format | Output Format |
|---|---|
| PNG | WebP |
| JPG / JPEG | WebP |
| HEIC | JPG (intermediate) → WebP |
| HEIF | JPG (intermediate) → WebP |

HEIC and HEIF formats are converted to JPG as an intermediate step before producing the final WebP output.

## ⚙️ How Optimization Works

Webpify uses [Sharp](https://github.com/lovell/sharp), a high-performance Node.js image processing library built on top of [libvips](https://libvips.github.io/libvips/). Sharp handles the actual encoding of each image into WebP format.

The conversion applies lossy compression at a minimum perceptible loss level, meaning the resulting file is significantly smaller while remaining visually identical to the original. This makes Webpify suitable for optimizing web assets without compromising perceived image quality.

WebP is natively supported by all modern browsers and is the recommended format for web images by Google.

## 🔗 Links

- [npm](https://www.npmjs.com/package/webpify-cli)
- [GitHub](https://github.com/Alejandro-BR/Webpify-cli)
- [Docker Hub](https://hub.docker.com/r/alejandrobr/webpify)

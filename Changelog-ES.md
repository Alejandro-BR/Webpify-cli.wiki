# Registro de cambios

Todos los cambios importantes de este proyecto se documentarán en este archivo.
El formato está basado en [Keep a Changelog](https://keepachangelog.com/es/1.0.0/).

---

## [Unreleased]

### Planeado — 2.1.0
- Nuevo flag `--replace`

### Planeado — 3.0.0 *(Cambio incompatible — solo Docker)*
- Imagen de Docker rediseñada para mejorar la usabilidad
- ⚠️ Los cambios incompatibles afectan solo a la imagen de Docker; el paquete npm no se ve afectado

### Planeado — 4.0.0
- Soporte de formato AVIF mediante el flag `--avif`

---

## [2.0.2] - 2026-XX-XX

### Añadido
- `CHANGELOG.md`
- Documentación de la wiki (inglés y español)

### Cambiado
- Mejorada la estructura y claridad del README
- Documentación
- Actualizado el flag `--about` para incluir información de Docker

---

## [2.0.1] - 2025-07-22

> Publicado como corrección para un problema de publicación en npm con 2.0.0. Funcionalmente idéntico.

### Corregido
- Problema de publicación en npm que impedía que 2.0.0 se etiquetara correctamente

---

## [2.0.0] - 2025-07-22

### Añadido
- Nuevo flag `--auto` para modo automático
- Nuevos flags: `--input`, `--output`, `--es`, `--about`
- Soporte para varios idiomas (inglés y español)
- Modos interactivo y no interactivo
- Comandos amigables `--version` / `-V` y `--help` / `-h`

### Cambiado
- Mejorada la arquitectura general

---

## [1.1.1] - 2025-02-25

> Última versión de la serie v1. Cerró la primera etapa de desarrollo de Webpify.
> v1.0.0 nació el 17 de febrero de 2025. Los cambios exactos por versión no se registraron.

- Conversión rápida y eficiente de PNG y JPG a WebP
- Conversión de HEIC y HEIF a JPG y WebP
- Uso de CLI simple
- Construido con Node.js y Sharp
- Optimización de imágenes para rendimiento web

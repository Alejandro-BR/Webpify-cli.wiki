# Webpify Docker

Imagen oficial de Docker para **Webpify CLI**.

Webpify convierte imágenes **PNG, JPG, HEIC y HEIF a WebP**.
Esta imagen de Docker ejecuta la CLI respetando su comportamiento original.

- [Docker Hub](https://hub.docker.com/r/alejandrobr/webpify)
- [GitHub - Webpify Docker](https://github.com/Alejandro-BR/Webpify-docker)

![Docker Version](https://img.shields.io/docker/v/alejandrobr/webpify/latest)
![Docker Pulls](https://img.shields.io/docker/pulls/alejandrobr/webpify)
![Docker Stars](https://img.shields.io/docker/stars/alejandrobr/webpify)

## 🐳 Uso con Docker

```bash
docker pull alejandrobr/webpify:latest
```

> [!IMPORTANTE]
> El modo interactivo no funcionará dentro de un contenedor.
>
> No uses `--input` junto con `--auto`.
> No son compatibles. Usa **uno u otro**, no ambos.


## 🚀 Inicio rápido desde Docker Hub

Puedes descargar y ejecutar la imagen de Webpify directamente desde Docker Hub.

### 1️⃣ Descargar la imagen

```bash
docker pull alejandrobr/webpify:latest
```

### 2️⃣ Ejecutar en modo automático (directorio actual)

```bash
docker run --rm -v $(pwd):/work alejandrobr/webpify:latest --auto
```

* `/work` se mapea a tu carpeta actual en el host.
* Convierte automáticamente todas las imágenes compatibles en la carpeta actual.

### 3️⃣ Ejecutar con carpetas de entrada/salida personalizadas

```bash
docker run --rm \
  -v /ruta/a/imagenes:/input \
  -v /ruta/a/salida:/output \
  alejandrobr/webpify:latest \
  --input /input \
  --output /output
```

* La carpeta de entrada `/input` se mapea a `/ruta/a/imagenes` en tu computadora.
* La carpeta de salida `/output` se mapea a `/ruta/a/salida`.
* Conversión completamente automática sin necesidad de confirmaciones.

### 4️⃣ Subir tus propios cambios (para contribuyentes / CI)

Si construyes una nueva imagen localmente y quieres subirla a Docker Hub:

```bash
docker build -t alejandrobr/webpify:latest .
docker push alejandrobr/webpify:latest
```

* `latest` siempre apuntará a la versión más reciente de tu imagen Docker.

## ℹ️ Notas para usuarios

* Esta imagen siempre instala la **última versión** de `webpify-cli` desde npm.
* Se ejecuta en modo no interactivo al usar `--auto` o `--input`.
* Ideal para pipelines de CI/CD, scripts o cualquier flujo de trabajo automatizado.
* Para uso interactivo, puedes omitir las opciones, pero Docker no proporcionará un prompt por defecto.

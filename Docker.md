# Webpify Docker

Official Docker image for **Webpify CLI**.

Webpify converts PNG, JPG, HEIC, and HEIF images to **WebP**.  
This Docker image runs the CLI in Docker, respecting its original behavior.

- [Docker Hub](https://hub.docker.com/r/alejandrobr/webpify)
- [GitHub - Webpify Docker](https://github.com/Alejandro-BR/Webpify-docker)

![Docker Version](https://img.shields.io/docker/v/alejandrobr/webpify/latest)
![Docker Pulls](https://img.shields.io/docker/pulls/alejandrobr/webpify)
![Docker Stars](https://img.shields.io/docker/stars/alejandrobr/webpify)



## 🐳 Docker Usage

```bash
docker pull alejandrobr/webpify:latest
````

> [!IMPORTANT]  
> Interactive mode will **not work** inside a container.
>
> When using Docker, you **must use either `--auto` or `--input`**.  

## 🚀 Quick Start with Docker Hub

You can pull and run the Webpify Docker image directly from Docker Hub.

### 1️⃣ Pull the image

```bash
docker pull alejandrobr/webpify:latest
````


### 2️⃣ Run in automatic mode (current directory)

```bash
docker run --rm -v $(pwd):/work alejandrobr/webpify:latest --auto
```

* `/work` maps to your current folder on the host.
* Automatically converts all supported images in the current folder.



### 3️⃣ Run with custom input/output folders

```bash
docker run --rm \
  -v /path/to/images:/input \
  -v /path/to/output:/output \
  alejandrobr/webpify:latest \
  --input /input \
  --output /output
```

* Input folder `/input` maps to `/path/to/images` on your computer.
* Output folder `/output` maps to `/path/to/output`.
* Fully automatic conversion without prompts.

### 4️⃣ Push your own changes (for contributors / CI)

If you build a new image locally and want to push it to Docker Hub:

```bash
docker build -t alejandrobr/webpify:latest .
docker push alejandrobr/webpify:latest
```

* `latest` will always point to the newest build of your Docker image.

## ℹ️ Notes for Users

* This image always installs the **latest version** of `webpify-cli` from npm.
* Runs in non-interactive mode when using `--auto` or `--input`.
* Ideal for CI/CD pipelines, scripts, or any automated workflow.
* For interactive use, you can omit flags, but Docker won't provide a terminal prompt by default.


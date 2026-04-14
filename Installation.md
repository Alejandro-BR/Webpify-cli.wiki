# Installation Guide

Welcome to Webpify CLI! This guide will help you install and get started with Webpify on your system.

## Prerequisites

![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A5%2018.0.0-339933?logo=node.js&logoColor=white)
![npm](https://img.shields.io/badge/npm-%E2%89%A5%209.0.0-CB3837?logo=npm&logoColor=white)

Before installing Webpify, ensure you have the following requirements:

| Requirement | Version |
|-------------|---------|
| **Node.js** | `≥ 18.0.0` |
| **npm** | `≥ 9.0.0` (included with Node.js) |

### Check Your Environment

Verify that you have Node.js installed:

```bash
node --version
npm --version
```

If you need to install or update Node.js, visit [nodejs.org](https://nodejs.org/).


## Installation Methods

### 1️⃣ Global Installation (Recommended)

Install Webpify globally to use it from any terminal directory:

```bash
npm i -g webpify-cli
```

After installation, you can run Webpify from anywhere:

```bash
webpify
```

**Benefits:**
- Access Webpify from any directory
- Convenient command-line access
- Easy updates with `npm update -g webpify-cli`

### 2️⃣ Temporary Installation (Using npx)

Run Webpify without installing it globally:

```bash
npx webpify-cli
```

**Use this method when:**
- You want to try Webpify without permanent installation
- You're using a shared environment
- You need a specific version for a project

### 3️⃣ Project Installation (Local)

Install Webpify as a project dependency:

```bash
npm install --save-dev webpify-cli
```

Then run it using:

```bash
npx webpify
```


## 🐳 Docker Setup

Webpify is available as a Docker image for automated workflows, CI/CD pipelines, and containerized environments.

![Docker Version](https://img.shields.io/docker/v/alejandrobr/webpify/latest)
![Docker Pulls](https://img.shields.io/docker/pulls/alejandrobr/webpify)
![Docker Stars](https://img.shields.io/docker/stars/alejandrobr/webpify)

### Pull the Docker Image

```bash
docker pull alejandrobr/webpify:latest
```

### Run Webpify in Docker

```bash
docker run -it alejandrobr/webpify:latest webpify
```

> [!IMPORTANT]
> **Interactive Mode Limitation:** Interactive mode is not supported in Docker containers. 
> Instead, use these alternatives:
> - Use `--auto` flag for automated processing
> - Use `--input` flag to specify input file

### Useful Resources

- 🐳 [Docker Hub - Webpify](https://hub.docker.com/r/alejandrobr/webpify)
- 🔧 [GitHub - Webpify Docker](https://github.com/Alejandro-BR/Webpify-docker)

## ✅ Verification

Verify that Webpify is installed correctly:

```bash
webpify --version
```

You should see the version number of your installed Webpify instance.

## 🆘 Troubleshooting

### Command Not Found

If you get a "command not found" error:

1. Ensure Node.js is installed: `node --version`
2. For global installation, update npm: `npm install -g npm@latest`
3. Reinstall Webpify: `npm i -g webpify-cli` (with administrator privileges on Windows)

### Permission Denied

On macOS/Linux, you may need to use `sudo`:

```bash
sudo npm i -g webpify-cli
```

Or use a Node version manager like [nvm](https://github.com/nvm-sh/nvm) to avoid permission issues.


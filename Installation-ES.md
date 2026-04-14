# Guía de Instalación

¡Bienvenido a Webpify CLI! Esta guía te ayudará a instalar y comenzar con Webpify en tu sistema.

## Requisitos Previos

![Node.js](https://img.shields.io/badge/Node.js-%E2%89%A5%2018.0.0-339933?logo=node.js&logoColor=white)
![npm](https://img.shields.io/badge/npm-%E2%89%A5%209.0.0-CB3837?logo=npm&logoColor=white)

Antes de instalar Webpify, asegúrate de tener los siguientes requisitos:

| Requisito | Versión |
|-----------|---------|
| **Node.js** | `≥ 18.0.0` |
| **npm** | `≥ 9.0.0` (incluido con Node.js) |


### Verifica Tu Entorno

Comprueba que Node.js esté instalado:

```bash
node --version
npm --version
```

Si necesitas instalar o actualizar Node.js, visita [nodejs.org](https://nodejs.org/).

## Métodos de Instalación

### 1️⃣ Instalación Global (Recomendado)

Instala Webpify globalmente para usarlo desde cualquier directorio de terminal:

```bash
npm i -g webpify-cli
```

Después de la instalación, puedes ejecutar Webpify desde cualquier lugar:

```bash
webpify
```

**Ventajas:**
- Acceso a Webpify desde cualquier directorio
- Acceso conveniente desde la línea de comandos
- Actualizaciones fáciles con `npm update -g webpify-cli`

### 2️⃣ Instalación Temporal (Usando npx)

Ejecuta Webpify sin instalarlo globalmente:

```bash
npx webpify-cli
```

**Usa este método cuando:**
- Desees probar Webpify sin instalación permanente
- Estés usando un entorno compartido
- Necesites una versión específica para un proyecto

### 3️⃣ Instalación en Proyecto (Local)

Instala Webpify como una dependencia del proyecto:

```bash
npm install --save-dev webpify-cli
```

Luego ejecútalo usando:

```bash
npx webpify
```

## 🐳 Configuración Docker

Webpify está disponible como una imagen de Docker para flujos de trabajo automatizados, pipelines CI/CD y entornos containerizados.

### Insignias de Docker

![Docker Version](https://img.shields.io/docker/v/alejandrobr/webpify/latest)
![Docker Pulls](https://img.shields.io/docker/pulls/alejandrobr/webpify)
![Docker Stars](https://img.shields.io/docker/stars/alejandrobr/webpify)

### Obtén la Imagen de Docker

```bash
docker pull alejandrobr/webpify:latest
```

### Ejecuta Webpify en Docker

```bash
docker run -it alejandrobr/webpify:latest webpify
```

> [!IMPORTANT]
> **Limitación del Modo Interactivo:** El modo interactivo no es compatible con contenedores Docker.
> En su lugar, utiliza estas alternativas:
> - Usa la bandera `--auto` para procesamiento automatizado
> - Usa la bandera `--input` para especificar archivo de entrada

### Recursos Útiles

- 🐳 [Docker Hub - Webpify](https://hub.docker.com/r/alejandrobr/webpify)
- 🔧 [GitHub - Webpify Docker](https://github.com/Alejandro-BR/Webpify-docker)

## ✅ Verificación

Verifica que Webpify se instaló correctamente:

```bash
webpify --version
```

Deberías ver el número de versión de tu instancia de Webpify instalada.

## 🆘 Solución de Problemas

### Comando No Encontrado

Si obtienes un error de "comando no encontrado":

1. Asegúrate de que Node.js esté instalado: `node --version`
2. Para instalación global, actualiza npm: `npm install -g npm@latest`
3. Reinstala Webpify: `npm i -g webpify-cli` (con privilegios de administrador en Windows)

### Permiso Denegado

En macOS/Linux, es posible que necesites usar `sudo`:

```bash
sudo npm i -g webpify-cli
```

O usa un gestor de versiones de Node como [nvm](https://github.com/nvm-sh/nvm) para evitar problemas de permisos.


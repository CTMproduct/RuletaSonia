# Ruleta BNI SuperNova para Railway

Este proyecto contiene la ruleta en un archivo `index.html` y un servidor Node.js mínimo para publicarla en Railway.

## Ejecutar localmente

```bash
npm start
```

Abre: http://localhost:3000

## Subir a Railway con GitHub

1. Crea un repositorio en GitHub.
2. Sube estos archivos al repositorio.
3. En Railway: New Project > Deploy from GitHub repo.
4. Selecciona el repositorio.
5. Railway detectará Node.js y usará `npm start`.
6. Cuando termine el deploy, genera el dominio público desde Settings/Networking.

## Subir a Railway con CLI

```bash
npm install -g @railway/cli
railway login
railway init
railway up
```


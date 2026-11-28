# M0x46 Finder

Petit service Node.js accompagné d'un script Lua et d'une configuration Docker.

## Fichiers
- `server.js` — serveur Node.js.
- `M0x46_Finder.lua` — script compagnon Lua.
- `Dockerfile` — instructions de construction de l'image.

## Docker
```bash
docker build -t m0x46-finder .
docker run --rm -p 8080:8080 m0x46-finder
```
Vérifier le port et les routes réellement définis dans `server.js` avant le déploiement.

## Développement
Utiliser une version de Node.js compatible avec le projet. Garder les identifiants et configurations locales hors de Git.

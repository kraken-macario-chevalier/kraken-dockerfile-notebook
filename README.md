# kraken-dockerfile-notebook

Job **notebook** dont le `Dockerfile` tient en une ligne :

```dockerfile
FROM ghcr.io/kraken-macario-chevalier/kraken-notebook
```

Tout le reste vient des instructions `ONBUILD` de l'image de base `kraken-notebook` (dépôt `kraken`, `images/notebook/Dockerfile.base`) : copie du job, installation des dépendances, utilisateur non-root, commande de lancement.

Le code du job est celui de `kraken-sample-notebook`. Pas de `kraken.yml` : la CI teste et construit l'image, mais ne déploie pas de DAG.

## Construire et lancer en local

```bash
docker build -t kraken-dockerfile-notebook .
docker run --rm kraken-dockerfile-notebook
```

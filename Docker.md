# Docker

```bash
cp .env.example .env
docker compose -f docker/compose.yaml --env-file .env up -d
docker compose -f docker/compose.yaml --env-file .env ps
docker compose -f docker/compose.yaml --env-file .env logs proxy
docker compose -f docker/compose.yaml --env-file .env down
```

## État de départ
Le fichier fourni fonctionne mais n'est pas sûr : à vous de trouver pourquoi.

## Cible
- Seul le proxy publie des ports (80 redirigé vers 443).
- Réseau `dmz` : proxy et application. Réseau `interne` (`internal: true`) : application et base.
- Le proxy atteint l'application, jamais la base.

## Piège du filtrage
Les ports publiés par Docker contournent les règles UFW. Filtrer dans la chaîne `DOCKER-USER`.

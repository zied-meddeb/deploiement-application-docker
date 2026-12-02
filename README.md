# Déploiement d'une application simple (Docker)

Application issue de https://github.com/NouraneZouabi/sources.git (dossier `app/` et `articles.sql`, non modifiés), déployée avec Docker :

- `myweb_container` : Apache + PHP 8.2 (extension pdo_mysql), port 8080
- `mysql_container` : MySQL 8.0 (base `test`, utilisateur `test`/`test`), données sur le volume `db-volume`

## Lancer

```
docker compose up -d --build
```

Puis ouvrir http://localhost:8080. Arrêter : `docker compose down`.

Rapport avec captures : `Deploiement_Application_Meddeb_Zied.pdf`.

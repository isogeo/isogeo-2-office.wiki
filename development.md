# Développement

## Structure du code

### Dossier `daemon`

Contient les fichiers d'installation/désinstallation/exécution du service Isogeo Worker lorsqu'il est exécuté chez le client final.

### Dossier `lib`

Contient le code JavaScript (exécuté par NodeJS) qui :

- gère la connexion avec Isogeo Worker Server (via RabbitMQ)
- liste les fichiers et bases de données à plat
- lance les workspaces FME
- envoie les JSON

Les dépendances sont gérées dans le fichier `package.json` et `yarn.lock`.

### Dossier `scripts`

Contient les workspaces FME (.fmw) et leurs dépendances.

### Dossier `tests`

Contient les tests fonctionnels unitaires, d'intégration et leurs dépendances.

Voir [Tests](tests).

----

## Versions

TO DOC

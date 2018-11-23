# Tests unitaires

## Environnement

Des tests permettent de rapidement identifier l'environnement d'installation (version de FME installée, licence...).

## Workbenchs FME

Les workspaces sont testés de 2 façons :

- sur leur structure (paramètres...)
- sur le résultat du traitement de données de test

### Structure des FMW

Les paramètres des FMW sont testés afin de garantir la cohérence entre les différents workspaces et l'évolutivité du produit.

### Données de test

Les tests reposent sur l'exécution d'un workspace et de la comparaison entre le résultat obtenu et un résultat témoin (`witness`) préalablement généré avec FME.

#### Données intégrées au dépôt

Certains jeux de données sont intégrés directement dans le projet (dans le dossier `tests\fixtures`) afin de pouvoir le tester partout où un FME est installé.

#### Données sur le réseau local Isogeo

Si les tests sont exécutés sur le réseau local d'Isogeo, les données situées dans `\\torcy\Data\SIG\SIG_DATA_SERVICE\TEST`sont également testées.

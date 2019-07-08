# Présentation et historique

## Historique

Isogeo to office (ou isogeo2office ou encore i2o) est une application tierce développée initialement au cours d’une prestation de services auprès de l’AEV à l’automne 2015. Elle a finalement présenté un intérêt pour d'autres utilisateurs Isogeo qui ont financé son évolution graphique et fonctionnelle. 

## Description

C'est une application bureautique pour Windows (mais fonctionne théoriquement également sur Mac et Ubuntu) dédiée à l’export en lot des fiches de métadonnées Isogeo vers des formats fichiers.

Elle utilise l’authentification de type application tierce de groupe (oAuth2 - flot *Client Credential Group*).

Elle a  différents objectifs et contraintes :

* fonctionner facilement sans installation lourde (exécutable Windows portable)
* être modulaire
* exporter un ou plusieurs partages dans un seul fichier Excel (.xlsx) ;
* exporter chaque fiche d’un partage dans un fichier Word (.docx) basé sur un modèle (template), le plus personnalisable possible ;
* exporter les métadonnées au format XML ISO19139 (échanges interopérables, sauvegarde...)
* générer des métriques sur le projet de catalogage

Le développement de l'application doit, dans la mesure du possible, réutiliser des composants ou code existants, notamment le SDK Python (pour la connexion à l'API) et le plugin QGIS (pour l'interface graphique avec PyQt).
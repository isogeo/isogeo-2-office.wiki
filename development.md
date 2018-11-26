# Développement

## Requirements

## System requirements

* Windows 7+. Note that should work on Debian too but has not been tested, so not guaranteed
* an Internet connection to [https://v1.api.isogeo.com/\*](https://v1.api.isogeo.com/) and [https://id.api.isogeo.com/\*](https://v1.api.isogeo.com/)
* rights to write on the output folder

## Python requirements

* Python 2.7.9+ installed and added to the environment path
* Python SetupTools and Pip installed (see: [get setuptools and pip on Windows](http://docs.python-guide.org/en/latest/starting/install/win/#setuptools-pip))
* [Microsoft Visual C++ Compiler for Python 2.7](https://www.microsoft.com/en-us/download/details.aspx?id=44266)
* Modules described in requirements.txt **and** requirements_dev.txt
* software able to read output files (*.docx, *.xlsx, *.xml)
* an Isogeo account (admin or 3rd party developer)


## Structure du code

### Dossier `i18n`

Contient les fichiers d'internationalisation de l'application. Ils sont générés à partir du code source et éditable via Qt Linguist.

### Dossier `modules`

Contient les différents sous-modules utilisés dans le projet :

* les modules Python
* les modules de l'interface graphique

### Dossier `resources`

Contient les éléments graphiques utilisés dans l'interface graphique.
Ils sont répertoriés dans le fichier `resources.qrc` à la racine du dépôt.

### Dossier `tests`

Contient les tests fonctionnels unitaires, d'intégration et leurs dépendances.

Voir [Tests](tests).

----

## Outils

### Visual Studio Code

Si le projet peut être développé avec n'importe quel IDE, l'utilisation de Visual Studio Code est recommandée de façon à pouvoir tirer parti de certaines configurations spécifiques incluses dans le dépôt.

#### Extensions

Extensions facilitant le développement :

* Python : 
* [PyQt Integration](https://marketplace.visualstudio.com/items?itemName=zhoufeng.pyqt-integration) :

#### Tâches

Le dépôt vient avec des tâches pré-configurées qui permettent d'automatiser les routines :

* build package
* compile UI
* test

> Voir [la doc officielle sur les tâches dans Visual Studio Code](https://code.visualstudio.com/Docs/editor/tasks).

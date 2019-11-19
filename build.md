# Build, packaging et déploiement

## Configurer le packaging

Le packaging de l'application en exécutable autonome est réalisé à l'aide de PyInstaller. La configuration du packaging réside dans le fichier [bundle_isogeo2office.spec](https://github.com/isogeo/isogeo-2-office/blob/master/bundle_isogeo2office.spec).

> Comme indiqué dans [sa documentation officielle](https://pyinstaller.readthedocs.io/en/stable/when-things-go-wrong.html#getting-the-latest-version), il est parfois nécessaire d'installer la version de développement PyInstaller. Par exemple : `python -m pip install -U git+https://github.com/pyinstaller/pyinstaller.git@develop#egg=PyInstaller`.

Ressources :

* les [fichiers specs de PyInstaller](https://pythonhosted.org/PyInstaller/spec-files.html)
* [comprendre PyInstaller](https://pythonhosted.org/PyInstaller/operating-mode.html)

----

## Build

### CI cloud

L'application est testée et compilée sur :

* [AppVeyor](https://ci.appveyor.com/project/GutsJM/isogeo-2-office/settings)
* [Azure DevOps Pipelines](https://dev.azure.com/isogeo/Isogeo%20to%20Office/)

Les configurations résident dans [les fichiers de configuration correspondants (*.yaml)](https://github.com/search?l=&q=language%3AYAML+repo%3Aisogeo%2Fisogeo-2-office&type=Code).

## Localement

Pour générer l'exécutable en environnement de développement :

```python
# dans l'environnement virtuel avec toutes les dépendances de développement
pyinstaller bundle_isogeo2office.spec
```

Il est aussi possible d'exécuter [le script Powershell _tool_build.ps1_](https://github.com/search?l=&q=repo%3Aisogeo%2Fisogeo-2-office+language%3APowerShell&type=Code) (ou la tâche correspondante dans Visual Studio Code).

The one-folder executable is located in *dist* folder.

### Mettre à jour la version

Pour changer le numéro de version :

* le fichier de référence de l'exécutable final : [bundle_version.txt](https://github.com/isogeo/isogeo-2-office/blob/master/bundle_version.txt)
* la version affichée dans l'interface graphique et qui sert pour la vérification au lancement : [IsogeoToOffice.py](https://github.com/isogeo/isogeo-2-office/blob/master/IsogeoToOffice.py#L80-L81)

Le commit correspondant à la version est étiqueté avec le même numéro que celui indiqué dans les 2 fichiers ci-dessus.

----

## Déploiement

Une version déployée correspond à un commit étiqueté (_tag_) qui est transformé en _Release_. L'application est automatiquement packagée et déployée sur un stockage Azure.


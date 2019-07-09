# Tests unitaires

Les tests requièrent la création de [`fixtures`](https://fr.wikipedia.org/wiki/Test_fixture) :

```powershell
python .\tests\fixturing.py
```

Ils sont ensuite lancés via [pytest](https://docs.pytest.org/en/latest/) dont la configuration réside dans [le fichier `setup.cfg`du dépôt](https://github.com/isogeo/isogeo-2-office/blob/master/setup.cfg#L4-L10) :

```powershell
python -m pytest --doctest-modules --junitxml=junit/test-results.xml --cov=com --cov-report=xml --cov-report=html --cov-append tests
```

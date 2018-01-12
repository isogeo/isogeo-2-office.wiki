Installation
======

## Quick installation and launch

1. Clone or download this repository ;
2. Open a command prompt in the folder and launch `pip install -r requirements.txt`. If you are on a shared machine with various tools related to Python, it's higly recomended to use a virtual environment. See: Python Virtualenvs on Windows and a [Powershell wrapper](https://bitbucket.org/guillermooo/virtualenvwrapper-powershell/) ;
3. Edit the *settings.ini* file and custom it with your informations. At less, you have to set *app_id* and *app_secret* with your own values. If you are behind a proxy, you should set the parameters too. ;
4. Launch **isogeo2office.py**

## Detailed deployment

1. Download and install the last Python 2.7.x version (64bits version is recomended except if you use Python with incompatibilty like arcpy): https://www.python.org/downloads/windows ;
2. Add Python to the environment path, with the System Advanced Settings or with *powershell* typing `[Environment]::SetEnvironmentVariable("Path", "$env:Path;C:\Python27\;C:\Python27\Scripts\", "User")` ;
3. Download [get_pip.py](https://bootstrap.pypa.io/get-pip.py) and execute it from a *powershell* prompt as administrator: `python get_pip.py` ;
4. Download the repository, open an **admin** *powershell* inside and execute: `pip install virtualenv` ;
5. Execute: `set-executionpolicy RemoteSigned` to allow powershell advanced scripts. ;
6. Create the environment: `virtualenv virtenv --no-site-packages` ;
7. Activate it: `.\virtenv\Scripts\activate.ps1`. Your prompt should have changed. ;
8. Get the dependencies, choosing between 32/64 bits versions: `pip install -r requirements_32bits.txt` or `pip install -r requirements_64bits.txt` ;

Your virtenv folder should look like this:

![Virtenv folder structure](img/virtualenv_content.png)

## Localization

It uses `.pot`, `.po` and `.mo`files to manage translations with [Python gettext implementation](https://docs.python.org/2/library/gettext.html#internationalizing-your-programs-and-modules).

`.pot`file generated with:

```batch
python "C:\Python27\Tools\i18n\pygettext.py" -d i18n\isogeo2office isogeo2office.py .\modules\ui_app_settings.py
```

or, for Python 3.5 :

```batch
python "C:\Program Files\Python35\Tools\i18n\pygettext.py" -d i18n\isogeo2office isogeo2office.py .\modules\ui\ui_app_settings.py .\modules\ui\frame_excel.py .\modules\ui\frame_word.py .\modules\ui\frame_xml.py .\modules\ui\frame_general.py .\modules\export\isogeo_stats.py
```

`.po`and `.mo` files edited and made with [POEdit](https://poedit.net/).

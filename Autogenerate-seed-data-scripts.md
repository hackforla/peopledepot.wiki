These instructions are based on [django 3.1 docs on initializing data](https://docs.djangoproject.com/en/3.1/howto/initial-data/).  The article describes how to autogenerate json from data, save it in a fixtures folder, use the fixture when running tests, and use the dumpdata command to populate data when migrating data.  The article does not clearly separate these three topics, but the information is there.

# Setup
These are general steps.  Your application may have more specific steps.  The steps presume you have set up the development environment for the app.

- Setup (activate) python env
- Identify directory for saving JSON files.  If none created, use `core/initial_data` if you want to be consistent with people depot.
- If applicable, run script from terminal to set up dev environment settings that at a minimum sets DJANGO_SETTINGS_MODULE.  It may already be incorporated into your scripts.  Here is an example of a script:
```
#!/bin/bash
(return 0 2>/dev/null) && sourced="true" || sourced="false"
if [ "$sourced" != "true" ]; then
    echo "Error, script not sourced.  Please run 'source ./set-dev-settings.sh'"
    exit 1
fi
export DJANGO_SETTINGS_MODULE=DjangoRestApisPostgreSQL.dev_settings
#!/bin/bash
(return 0 2>/dev/null) && sourced="true" || sourced="false"
if [ "$sourced" != "true" ]; then
    echo "Error, script not sourced.  Please run 'source ./set-dev-settings.sh'"
    exit 1
fi
export DJANGO_SETTINGS_MODULE=DjangoRestApisPostgreSQL.dev_settings
```

# Create JSON file with data

## Autogenerate JSON
You can use any of these commands to autogenerate JSON:

```
python3 manage.py dumpdata <app_name>.<model_name> > <filename>.json
python3 manage.py dumpdata <app_name> > <filename>.json
python3 manage.py dumpdata > <filename>.json
```

Examples:
```
python3 manage.py dumpdata knowledgebase.gdocs > fixtures/knowledgebase-gdocs.json
python3 manage.py dumpdata auth > auth.json
python3 manage.py dumpdata > alldata.json # note: this will also include log data which you should manually delete
```
Here's an example for what a simple Person model might look like in JSON:

```
[
  {
    "model": "myapp.person",
    "pk": 1,
    "fields": {
      "first_name": "John",
      "last_name": "Snow"
    }
  },
  {
    "model": "myapp.person",
    "pk": 2,
    "fields": {
      "first_name": "Paul",
      "last_name": "McCartney"
    }
  }
]
```

## Autogenerate Security Groups and Permissions (Authentication and Authorization) JSON
`python3 manage.py dumpdata auth > auth.json`


## Edit JSON file
- **Format document**: Use your editor's autoformat for better readability.
- **REMOVE NON-JSON**: The JSON file may have output that is generated before the JSON data.
And here’s that same fixture as YAML:

- model: myapp.person
  pk: 1
  fields:
    first_name: John
    last_name: Snow
- model: myapp.person
  pk: 2
  fields:
    first_name: Paul
    last_name: McCartney
You’ll store this data in a fixtures directory inside your app.

# Methods for Loading Data
## Manually Loading Data
- Run a script or run commands from terminal to load data.  This is the simplest of the three methods.

Example script:
```
source scripts/set_dev.sh
python3 manage.py loaddata <json data directory>/<filename>.json
```
## Modify migration
Method 1: Create a script migrate-and-seed.sh that calls both migrate and seeddata.  This script can only be executed once for a database.
```
scrips/dev-settings.sh
python3 manage.py migrate
python3 manage.py loaddata <json data directory>/<filename>.json
```
Method 2: Add migration to existing sequenced model script.  

This can be useful if people are already using the application and are at different states of migration.  If you have not released and you want to delete and regenerate model scripts, the changes would get overridden.

For instance, let's say you add a new model books and then run makemigrations.  You can modify 0006_books.py to populate books.  If you plan on regenerating scripts, the 0006_books.py may get deleted.

```
... (create book model)
python3 manage.py loaddata <path to json data file>/book.json
```

Method 3: Create a new sequenced load script

Example code:
```
Script name: 0003_load_books.py

from django.db import migrations

def loadJsonData(app, schema_editor):
    print("Loading JSON data for books")
    python3 manage.py loaddata <path to json data file>/book.json

    
class Migration(migrations.Migration):


    dependencies = [
        ("knowledgebase", "0006_books"),
    ]

    operations = [
        migrations.RunPython(loadJsonData),
    ]
```
# Resources
- [django 3.1 docs on initializing data](https://docs.djangoproject.com/en/3.1/howto/initial-data/)
- [Automating Data Seed for Tests](https://rmdra08.medium.com/automate-data-seeding-in-tests-for-django-applications-67369373d6b9)


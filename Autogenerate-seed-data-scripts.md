These instructions are based on [django 3.1 docs on initializing data](https://docs.djangoproject.com/en/3.1/howto/initial-data/).  The article describes how to autogenerate json from data, save it in a fixtures folder, use the fixture when running tests, and use the dumpdata command to populate data when migrating data.  The article does not clearly separate these three topics, but the information is there.

# Setup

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
```
python3 manage.py loaddata <filename>.json
```, where <fixturename> is the name of the fixture file you’ve created.
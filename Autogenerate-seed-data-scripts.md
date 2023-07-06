According to [django 3.1 docs](https://docs.djangoproject.com/en/3.1/howto/initial-data/) You can seed your database by creating fixtures. The most straightforward way of creating a fixture if you’ve already got some data is to use the manage.py dumpdata command. e.g.

python3 manage.py dumpdata <app_name>.<model_name>  > ./fixtures/<model_name>.json
Or, you can write fixtures by hand; fixtures can be written as JSON, XML or YAML.

As an example, though, here’s what a fixture for a simple Person model might look like in JSON:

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

Loading data is easy: just call manage.py loaddata <fixturename>, where <fixturename> is the name of the fixture file you’ve created.
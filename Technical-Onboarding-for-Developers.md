### Getting started

Follow these guides to get started with the project

1. [How to build and run the project](https://hackforla.github.io/peopledepot/CONTRIBUTING/).
    - For experienced developers: fork and clone the project, then do [this subsection to run it in docker](https://hackforla.github.io/peopledepot/CONTRIBUTING/#23-build-and-run-using-docker-locally)
1. [How to authenticate with Cognito and work with the API](<https://github.com/hackforla/peopledepot/wiki/Cognito-authentication-workflow-(pre-deployment)>)

Please post any problems in the slack channel so we can fix/improve the pages. Or better yet, help in fixing them yourself.

### Quick links to resources

1. Project

    - [Slack channel](https://hackforla.slack.com/archives/C02PTACSRJQ) where we have ephemeral project discussions. Permanent discussions should be done in GitHub issues.
    - [Code repository](https://github.com/hackforla/peopledepot/) where we keep the code.
    - [GH Pages Documentation](https://hackforla.github.io/peopledepot/) where we keep code-related docs. This is synced to the current state of the `main` branch.
    - [Wiki documentation](https://github.com/hackforla/peopledepot/wiki) where we keep project but not code-related documentation.
    - [Project Board][project board] where we track the project's progress.

1. Design

    - [Entity Relationship Diagram (ERD)][ERD]
    - [PD: Table and Field definitions](https://docs.google.com/spreadsheets/d/1x_zZ8JLS2hO-zG0jUocOJmX16jh-DF5dccrd_OEGNZ0/) - this spreadsheet has grown beyond its original scope and now contains data that will be imported into the DB.

### Work to be done

Currently, we need to build out the database to support the VRMS project, as described in the [temporary roadmap](https://github.com/hackforla/peopledepot/wiki/Quick-roadmap)

We need help and have guides to do the following:

1. [~~Create issues for creating new tables~~](https://github.com/hackforla/peopledepot/wiki/Create-Table-issues-data-gathering-workflow)
1. [Write code to create models and API endpoints](https://hackforla.github.io/peopledepot/how-to/add-model-and-api-endpoints/)

What issues to work on:

1. Model (table) creation

    1. There are [`good first issue`](https://github.com/orgs/hackforla/projects/61/views/1?filterQuery=good+first+label%3A"good+first+issue") issues in the [Project board]'s Prioritized Backlog. What makes them "easy" is they are generally tables/models/that can stand alone, without relationships to other models.

    1. After finishing one of those, the next issue to work on might be a table/model that relates to your first one. These usually have a single relationship. See the [ERD][ERD] to see which one it is. For the `language` model, it would be the `project_language_xref` model.

    1. Another type of model comes with initial data. These are very similar to the `good first issue` issues except for the extra data that need to be coded in. There's a guide on [how to add migration files for initial data](https://hackforla.github.io/peopledepot/how-to/create-initial-data-migrations/) to help in doing that.

    1. Lastly, there's the rest of the models.

1. Larger issues or groups of issues (epics)

    - Permissions implementation
    - Events schema redesign
    - Documentation (structure and content)
    - Deployment to AWS
    - Local self-sufficient setup (not relying on external services like cognito and S3)
    - Reference client for the backend

#### Issue workflow

1. Assign the issue to yourself and move it to "In progress" column.
1. Follow the steps in the issue description to complete the issue.
1. Make sure to comment your ETA and Availability when you first assign yourself.

### Development tools

For Windows, the best way is to install wsl and vscode in the order suggested [here](https://code.visualstudio.com/docs/remote/wsl). Then install git from wsl.

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
1. POSIX-style shell (bash is a common one)
    1. Linux and macOS already come with one
    1. Windows
        1. Install wsl or wsl2 with Ubuntu.
        1. Alternatively, install git with git-bash shell (can work, but not officially supported by this project)
1. VS Code (preferred because of the plugins below) or other code editor
    1. Plugins (for VS Code)
        1. Remote Development (or at least Remote - Containers) - allows Code to use the environment inside a docker container for discovering code issues. Otherwise, it will think all the django imports are missing.
        1. Pylance - python language support. Also supports black code formatter if it's installed
        1. Markdown Preview Enhanced - for previewing markdown, with support for diagrams, including mermaid and plantuml
        1. ShellCheck - lint for shell scripts
        1. hadolint - lint for Dockerfile
1. Docker (Docker Engine or Docker Desktop) and docker-compose
1. ModHeader browser plugin - for setting authentication header

### Developer learning resources

- Python
    1. Very basic intro - [DjangoGirls Python Intro](https://tutorial.djangogirls.org/en/python_introduction/)
    1. Best practices - [testdriven.io Python Guides](https://testdriven.io/guides/complete-python/)
    1. Software architecture - [Architecture Patterns with Python](https://www.cosmicpython.com/book/preface.html)
    1. TDD and Django - [Test-Driven Development with Python](http://www.obeythetestinggoat.com/)
- Django (just the models, not the templates)
    1. Very basic intro - [DjangoGirls Django Tutorial](https://tutorial.djangogirls.org/en/django_start_project/)
    1. Official tutorial - [djangoproject.com tutorials](https://docs.djangoproject.com/en/4.1/intro/tutorial01/)
    1. Best practices - [Hacksoft's Django style guide](https://github.com/HackSoftware/Django-Styleguide)
- Django REST Framework
    1. Official project tutorial - [django-rest-framework.org tutorials](https://www.django-rest-framework.org/tutorial/1-serialization/)
    1. Best practices - [Hacksoft's Django style guide APIs and Serializers](https://github.com/HackSoftware/Django-Styleguide?tab=readme-ov-file#apis--serializers)

[project board]: https://github.com/orgs/hackforla/projects/61/
[ERD]: https://lucid.app/lucidchart/ac2f3e81-00d2-4257-b1fc-266d7f0a4cbe/view
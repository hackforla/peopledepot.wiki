## Getting started

Follow these guides to get started with the project

1. [How to build and run the project](https://github.com/fyliu/peopledepot/blob/initial-data-migration-36/docs/contributing.md).
1. [How to authenticate with Cognito and work with the API](https://github.com/hackforla/peopledepot/wiki/Cognito-authentication-workflow-(pre-deployment))


## Work to be done

Currently, we need to build out the database to support the VRMS project, as described in the [temporary roadmap](https://github.com/hackforla/peopledepot/wiki/Quick-roadmap)

We need help and have guides to do the following:
1. [~~Create issues for creating new tables~~](https://github.com/hackforla/peopledepot/wiki/Create-Table-issues-data-gathering-workflow)
1. [Write code to create models and API endpoints](https://github.com/fyliu/peopledepot/blob/recurring_event-model/docs/how-to/add-model-and-api-endpoints.md)

We have an issue to keep track of tables creation progress for VRMS
1. [Tables to add for VRMS](https://github.com/hackforla/peopledepot/issues/25)

## Development tools

For Windows, the best way is to install wsl and vscode in the order suggested [here](https://code.visualstudio.com/docs/remote/wsl). Then install git from wsl.

1. [Git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)
1. POSIX-style shell (bash is a common one)
   1. Linux and OSX already comes with one
   1. Windows
      1. Install wsl or wsl2 with Ubuntu.
      1. Alternatively, install git with git-bash shell
1. VS Code (preferred because of the plugins below) or other code editor
   1. Plugins (for VS Code)
      1. Remote Development (or at least Remote - Containers) - allows Code to use the environment inside a docker container for discovering code issues. Otherwise, it will think all the django imports are missing.
      1. Pylance - python language support. Also supports black code formatter if it's installed
      1. Markdown Preview Enhanced - for previewing markdown, with support for diagrams, including mermaid and plantuml
      1. ShellCheck - lint for shell scripts
      1. hadolint - lint for Dockerfile
1. Docker Desktop and Docker-compose
   1. It's best to install
1. ModHeader browser plugin - for setting authentication header


## Developer Resources

- Python
   1. testdriven.io
- Django
   1. djangoproject.com
   1. https://docs.djangoproject.com/en/4.1/intro/tutorial01/
- Django REST Framework
   1. django-rest-framework.org
   1. https://www.django-rest-framework.org/tutorial/quickstart/
   1. https://www.django-rest-framework.org/tutorial/1-serialization/

## Troubleshooting

1. Windows without a development environment
   - Install WSL or WSL2. Ubuntu is good if you don't know what to choose
   - Instructions from VS Code on how to set up

## Getting started

Follow these guides to get started with the project

1. [How to build and run the project](https://github.com/fyliu/peopledepot/blob/recurring_event-model/docs/contributing.md).
1. [How to authenticate with Cognito and work with the API](https://github.com/hackforla/peopledepot/wiki/Cognito-authentication-workflow-(pre-deployment))


## Work to be done

Currently, we need to build out the database to support the VRMS project, as described in the [temporary roadmap](https://github.com/hackforla/peopledepot/wiki/Quick-roadmap)

We need help and have guides to do the following:
1. [~~Create issues for creating new tables~~](https://github.com/hackforla/peopledepot/wiki/Create-Table-issues-data-gathering-workflow)
1. [Write code to create models and API endpoints](https://github.com/fyliu/peopledepot/blob/recurring_event-model/docs/how-to/add-model-and-api-endpoints.md)

We have an issue to keep track of tables creation progress for VRMS
1. [Tables to add for VRMS](https://github.com/hackforla/peopledepot/issues/25)

## Development tools

1. VS Code or other code editor
   1. Plugins (for VS Code)
      1. Remote Development (or at least Remote - Containers) - allows Code to use the environment inside a docker container
      1. Pylance - python language support. Supports black code formatter if it's installed
      1. Markdown Preview Enhanced - for previewing markdown, with support for diagrams, including mermaid and plantuml
      1. ShellCheck - lint for shell scripts
      1. hadolint - lint for Dockerfile
1. ModHeader browser plugin - for setting authentication header

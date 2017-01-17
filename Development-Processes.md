## General Development

General development will be done locally on each developers local machines and environments. All local environments are setup to mirror servers as close as possible. Once a feature has been developed, it will be committed (see guidelines below) and code reviewed (see guidelines below). If that passes inspection, it will be pushed and automatically built in a staging environment to be tested on a server (in case anything breaks from Windows to Linux) and once that's complete, it will be pushed to production.

See [Development Environments]() for more information on this topic.

## Commit Guidelines

All commits should have the following title "[card id] - [task title]" where card id is the Trello card ID (for easy reference later on) and task title is the title of the Trello card. The commit message itself should describe what was done in a little more detail. Once the task has been committed, move the associated card to code review so it can be reviewed by another developer.

By default, Trello cards don't show IDs, so you can use a Chrome bookmarklet to unhide the hidden ID class. In order to use the bookmarklet, create a new bookmark with the following:

    javascript:(function(){$(".card-short-id").removeClass("hide")})()

Once viewing the Trello board, click the bookmarklet to reveal the IDs.

## Code Standards

## Code Review
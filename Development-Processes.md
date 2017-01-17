## General Development

General development will be done locally on each developers local machines and environments. All local environments are setup to mirror servers as close as possible. Once a feature has been developed, it will be committed (see guidelines below) and code reviewed (see guidelines below). If that passes inspection, it will be pushed and automatically built in a staging environment to be tested on a server (in case anything breaks from Windows to Linux) and once that's complete, it will be pushed to production.

See [Development Environments]() for more information on this topic.

## Commit Guidelines

All commits should have the following title "[card id] - [task title]" where card id is the Trello card ID (for easy reference later on) and task title is the title of the Trello card. The commit message itself should describe what was done in a little more detail. 

By default, Trello cards don't show IDs, so you can use a Chrome bookmarklet to unhide the hidden ID class. In order to use the bookmarklet, create a new bookmark with the following:

    javascript:(function(){$(".card-short-id").removeClass("hide")})()

Once viewing the Trello board, click the bookmarklet to reveal the IDs.

Before committing, go over the following checklist to ensure everything has been completed:

1. Everything in the task description has been completed
2. Code users LF line endings and not CRLF
3. Code follows proper coding standards (see below)
4. Code has an associated test plan (if applicable)

If everything is correct, commit the code to **DEV Branch** and move the task in Trello to Code Review. You should **never** commit to Staging or Master directly.

## Code Standards

## Code Review
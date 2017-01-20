## General Development

General development will be done locally on each developers local machines and environments. All local environments are setup to mirror servers as close as possible. Once a feature has been developed, it will be committed (see guidelines below) and code reviewed (see guidelines below). If that passes inspection, it will be pushed and automatically built in a staging environment to be tested on a server (in case anything breaks from Windows to Linux) and once that's complete, it will be pushed to production.

We will work in sprints of **one week** in length (following the SCRUM process), starting on Monday and ending on Sunday. Each week, meetings regarding the upcoming sprint will be held. The discussions from such meetings will determine the tasks that get promoted from the backlog to the upcoming sprint.

See [Development Environments]() for more information on this topic.

## Commit Guidelines

All commits should have the following title "[card id] - [task title]" where card id is the Trello card ID (for easy reference later on) and task title is the title of the Trello card. The commit message itself should describe what was done in a little more detail. 

By default, Trello cards don't show IDs, so you can use a Chrome bookmarklet to unhide the hidden ID class. In order to use the bookmarklet, create a new bookmark with the following:

    javascript:(function(){$(".card-short-id").removeClass("hide")})()

Once viewing the Trello board, click the bookmarklet to reveal the IDs.

Before committing, go over the following checklist to ensure everything has been completed:

1. Everything in the task description has been completed
2. Code uses LF line endings and not CRLF
3. Code follows proper coding standards (see below)
4. Code has an associated test plan (if applicable)

If everything is correct, commit the code to **DEV Branch** and move the task in Trello to Code Review. You should **never** commit to Staging or Master directly.

## Code Standards

This project follows regular HTML, CSS / SASS, and JavaScript standards. All code should be written in accordance with those standards in order to maintain consistency.

For HTML, any non-framework related divs should have end comments. Also, you should run the **atom-beautify** package before committing any HTML code to ensure it's properly formatted.

For CSS / SASS, you should not create unnecessary selectors or nest elements when there is no need for them to be nested.

For JavaScript, you should use the package **linter** with **linter-jshint** in order to ensure any JavaScript code is keeping with standards. No setup is required for JsHint as we use the default recommended configuration.

## Code Review

No code should make it to any server without being properly code reviewed first. As a rule of thumb, you cannot code review any code you write and it must be code reviewed by another developer. If the completed software task is large and or complex, then assign two developers for code review to ensure maximum fidelity of the written code.

The general process for code review is as follows:

1. Review the developer's task description to get an idea of what it's about. If needed, talk to the developer for a better explanation.
2. Check for basic code standard violations (linter warnings, CRLF line endings, etc) and if they provided a test plan (if applicable)
3. Review the code logic
3a. If the logic doesn't make sense or if the performance could be drastically improved, send it back to the developer.
4. Test the code locally
5. Run through the test plan (if applicable)
6. If everything works, merge code into Staging.
7. Retest code on staging as well as the test plan
8. Move the task to complete

After every weekly sprint, we will archive any task in "complete" in order to keep the board a little cleaner.
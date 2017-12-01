## Getting Started

Before working on the server-side, you must complete the setup. To do this, first run `npm install` from the project root. This will install all server-side dependencies. 

After that is complete, open the `variables.env.example` file and insert all the required values and rename it to `variables.env`. This file is responsible for all sensitive and unversioned information; it should never be added to version control with values in it.

After this in complete, you can run any of the following commands from the root:

* `npm start` - starts the node server (production command)
* `npm run watch` - concurrently runs nodemon and the client server
* `npm run data:add` - adds test data
* `npm run data:remove` - removes all data (WARNING: this removes data and cannot be undone)
* `npm test` - runs the mocha server-side test suite

## General Information

## Workflow

## Controllers

## Handlers

## Models

## Routes

## Tests
## Getting Started

Before working on the server-side, you must complete the setup. To do this, first run `npm install` from the `/client` folder root. This will install all client-side dependencies. 

After that is complete, open the `config.sample.js` file and insert all the required values and rename it to `config.js`. This file is responsible for all sensitive and unversioned information on the client side; it should never be added to version control with values in it.

After this in complete, you can run any of the following commands from the `/client` folder root:

* `npm start` - starts the react server (don't need to run, instead run `npm run watch` from root to run both client and server concurrently)
* `npm run build` - compiles a static React build for production
* `npm run test:exit` - runs all client-side tests and exits upon completion
* `npm test` - runs the jest client-side test suite and watches for changes
* `npm run eject` - ejects from create-react-app (NOTE: this cannot be undone)

## General Information

## Workflow

## Components

## Containers

## API Interaction

## Tests
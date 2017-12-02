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

The client-side runs on `React`, specifically, it was created using the `create-react-app` in order to remove time consuming configuration. The client-side is a collection of React components that make calls to the server-side API and display the results to the user. Since the client-side runs on React, it is also a single-page application, meaning the page isn't reloaded unless absolutely necessary, instead, new components are rendered.

## Workflow

The general workflow of the client-side is as follows:

1. Container calls the server-side API
2. Result gets sent to necessary components as well as any functions / states needed
3. Component handles information and displays it to the user
4. Where appropriate, component uses props to make calls back to the container, which in turn may make calls to the API (i.e. for adding a new client, project, etc.)

## Adding Functionality

To add new features, this general process is followed:

* Check if an appropriate parent container exists (i.e. if it's a new client component, the Client container exists)
  * If so, skip to next step
  * If not, create the new container (if required)
* Check if the required API function call exists in `api.js` (i.e. if you need to get all clients, the API function already exists)
  * If so, skip to next step
  * If not, use axios to create a new API function in the same file
* Create the new component(s) for the feature
  * Ensure all high-level information is based from the parent container, where possible
  * Follow React best practices

All new functionality should have associated tests where possible (see below).

## Public Assets

The `/public` folder contains all static files that aren't manipulated in the React environment. This includes static assets (CSS, images, etc.), uploads, the main `index.html` file that React mounts to, and more.

### Editing Styles

If you wish to edit styles, simply navigate to the `/client` directory and run `gulp watch` (need `gulp` installed globally via `npm i -g gulp`). Next, make changes to files within `/scss` and it will be properly compiled to CSS which is already included in the app.

## Components

## Containers

## API Interaction

## Tests
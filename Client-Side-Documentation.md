## Getting Started

Before working on the client-side, you must complete the setup. To do this, first run `npm install` from the `/client` folder root. This will install all client-side dependencies. 

After that is complete, open the `config.sample.js` file and insert all the required values and rename it to `config.js`. This file is responsible for all sensitive and unversioned information on the client side; it should never be added to version control with values in it.

After this in complete, you can run any of the following commands from the `/client` folder root:

* `npm start` - starts the react server (don't need to run, instead run `npm run watch` from root to run both client and server concurrently)
* `npm run build` - compiles a static React build for production
* `npm run test:exit` - runs all client-side tests and exits upon completion
* `npm test` - runs the jest client-side test suite and watches for changes
* `npm run eject` - ejects from create-react-app (NOTE: this cannot be undone)

## General Information

The client-side runs on `React`, specifically, it was created using the `create-react-app` in order to remove time consuming configurations. Moreover, `React Router` is used to easily handle routing between components. The client-side is a collection of React components that make calls to the server-side API and display the results to the user. Since the client-side runs on React, it is also a single-page application, meaning the page isn't reloaded unless absolutely necessary, instead, new components are rendered.

## Workflow

The general workflow of the client-side is as follows:

1. Container calls the server-side API
2. Result gets sent to the necessary components as well as any necessary functions / states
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

## Containers

Containers are React components that wrap a bunch of subcomponents and handle routing for all of those subcomponents. There are 6 primary containers:

### App

This container is the component that wraps the entire React app and is what gets mounted to `index.html`. It contains the following custom functions:

* `setActiveTab(tab)` - sets the active tab on the Header component
* `addNotification(message, type)` - adds a toast notification visible to the user
* `isLoggedIn()` - API call to see if the user is logged in
* `loggedIn(user)` - adds the user to local storage and sets isLoggedIn state to true
* `logout()` - logs the user out

### Account

This container wraps all user account related components. It contains the following custom functions:

* `handleSubmit(e)` - handles submission for user account updates
* `updateUser(user)` - API call to update a user account

### Client

This container wraps all client related components. It contains the following custom functions:

* `setActiveSubtab(tab)` - sets the active subtab on the Submenu component
* `getClients(query)` - API call to get clients based on a query
* `getUsers(query)` - API call to get users based on a query
* `getReferrals()` - API call to get referral types
* `addToClients(client)` - add client to client state object
* `removeFromClients(id)` - remove client from client state object
* `updateClients(client)` - update client from client state object
* `sortByKey(array, key)` - sorts an array based on a key
* `renderError(formError)` - spits out an error message to user

### Project

This container wraps all project related components. It contains the following custom functions:

* `setActiveSubtab(tab)` - sets the active subtab on the Submenu component
* `getTypes()` - API call to get all project types
* `getClients(query)` - API call to get clients based on a query
* `getProjects(query)` - API call to get projects based on a query
* `removeFromProjects(id)` - remove project from project state object
* `sortByKey(array, key)` - sorts an array based on a key
* `renderError(formError)` - spits out an error message to user
* `contentLoaded()` - checks if all necessary content is loaded

### Settings

This container wraps all settings related components. It contains the following custom functions:

* `setActiveSubtab(tab)` - sets the active subtab on the Submenu component
* `getRoles()` - API call to get all user roles
* `getUsers(query)` - API call to get users based on a query
* `addToUsers(user)` - add user to user state object
* `removeFromUsers(id)` - remove user from user state object
* `updateUsers(user)` - update user in user state object
* `sortByKey(array, key)` - sorts an array based on a key
* `renderError(formError)` - spits out an error message to user

### Stats

This container wraps all stats related components. It contains the following custom functions:

* `setActiveSubtab(tab)` - sets the active subtab on the Submenu component

## Components

Components are React components that are inside a container and handle user functionality or display data. There are 6 main types of components: client, project, setting, stats, user, and general.

### Client Components

The available client components are:

* Add - rendered when adding a new client
* Directory - rendered when viewing the client directory
* Edit - rendered when editing a client
* Note - rendered when adding a note to a client
* Submenu - rendered as the submenu above the main header when viewing any client component
* View - rendered when viewing a client

### Project Components

The available project components are:

* Add - rendered when adding a new project
* CostUpdate - rendered when adding a cost update to a project
* Directory - rendered when viewing the project directory
* Edit - rendered when editing a project
* File - rendered when adding a file to a project
* Gallery - rendered when a photo gallery is needed
* Note - rendered when adding a note to a project
* Photo - rendered when adding a photo to a project
* Product - rendered when adding a product to a project
* Submenu - rendered as the submenu above the main header when viewing any project component
* View - rendered when viewing a project 

### Setting Components

The available setting components are:

* Referrals - rendered when editing referral types
* Submenu - rendered as the submenu above the main header when viewing any setting component
* Types - rendered when editing project types

### Stats Components

The available stats components are:

* Filter - renders the filter used on each stat page
* Referral - rendered when viewing sales volume by referral type
* Salesmen - rendered when viewing sales volume by salesman
* Submenu - rendered as the submenu above the main header when viewing any setting component
* Total - rendered when viewing total sales volume
* Type - rendered when viewing sales volume by project type

### User Components

The available user components are:

* Add - rendered when adding a new user
* Directory -  rendered when viewing the user directory
* Edit - rendered when editing a user
* View - rendered when viewing a user

### General Components

The available general components are:

* ChartsWrapper - wrapping component for Chart.js
* ClickOutside - component used to determine if an element was clicked outside
* Header - the main system header
* Home - the home page component
* Loading - the loading component
* LoginForm - the login form component
* Map - wrapper component for Google Maps
* NoMatch - the 404 page component
* PikadayWrapper - wrapping component for Pikaday
* TagSelectorWrapper - wrapping component for TagSelector

## API Interaction

Since the client-side is constantly making requests to the server-side API, we need a way to handle that efficiently and not need to repeat it over and over. In order to accomplish this, the `api.js` file is used in the `/src` directory. This file uses `axios` to make requests to the API and return the result to wherever it was called.

An example function from the file is as follows:

```javascript
export const getClient = query => {
  return axios
    .get(`/api/clients/${query.id}?access_token=${query.access_token}`)
    .then(resp => resp.data);
};
```

This gets a specific client by calling the `/api/clients/:id` route and by passing in the authentication token. If the token is valid, the result would then be returned and used as needed.

An example on how this would be used in a component is as follows:

```javascript
import * as api from '../../api';

// <-- Some code here -->

getClient(id) {
  const query = {
    id,
    access_token: JSON.parse(sessionStorage.getItem('user')).access_token
  }

  api.getClient(query).then(client => {
    this.setState({ client });
  });
}
```

The above code is a function created in a component that calls the client-side API handler function `getClient` and stores the returned result in the components state in which it can then be displayed to the user.

## Tests

All components and containers have associated tests to ensure they are rendered correctly without error. Moreover, they also generate snapshots to help find potential UI bugs. All tests are written with `Jest` and `Enzyme`. These tests can be found in `/src/__tests__` and can be run by running `npm test` from the root of the `/client` directory. Moreover, new mocked functionality can be added to `/src/__mocks__`. Initial test setup can also be found in `/src/setupTests.js`.

An example test is as follows:

```javascript
it('should render correctly', () => {   
  // Create mock functions / spies
  const setActiveSubtabMock = jest.fn();
  const renderErrorMock = jest.fn();

  // Shallow render it
  const wrapper = shallow(
    <Add setActiveSubtab={setActiveSubtabMock} renderError={renderErrorMock}/>
  );

  // Compare to old snapshot
  expect(shallowToJson(wrapper)).toMatchSnapshot();

  // Check set active subtab is called and with correct value
  expect(setActiveSubtabMock).toHaveBeenCalledTimes(1);
  expect(setActiveSubtabMock.mock.calls[0][0]).toBe(2);
});
```

The above code tests whether the client Add component is rendered correctly. It creates the necessary mock functions and then shallow renders the component using Enzyme. Next, it compares the result to the stored snapshot to ensure no unexpected UI changes are present. Finally, it checks to ensure that the proper functions (mocks) were called upon render.

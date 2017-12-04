# Overview

## Application Structure
![Overview](https://i.imgur.com/OJlqbel.jpg)

The application is structured such that there are 2 main components: the client and the server. The client handles all interactions with the server API and when deployed, it is built and served statically to the user. The server handles all backend logic and api calls made to it.

In general, once the client completes an action, it makes the necessary call to `api.js` (For example, `getClients()`) which in turn makes a request to the server's REST API. The server then returns data to the client in JSON format where the client then uses it as needed.

## Server Diagram

![Server Diagram](https://i.imgur.com/cVMe5QQ.jpg)

The server is based on Node.js and Express.js and handles all backend logic (specifically Model and Controller logic). When in production, this interacts with and serves the Client static build.

## Client Diagram

![Client Diagram](https://i.imgur.com/nw2baLb.jpg)

The client is based on React.js and runs it's own server when in development, however in production, a static build is created (`npm run build`) and is served to the server in that way.

# Detailed Breakdown

## Root

The root of the application simply contains our `package.json` file with all necessary development and production dependencies for the server side. It also contains config files for Travis CI, Heroku, Git, and ESLint. The root is also where you can run your necessary NPM scripts to start the necessary environments, such as `npm run watch` to start both the client and the server in development mode.

## Client

The client portion of the application contains all "view" related code that is served to the client. It uses React and therefore in production, it is served statically via Express.js.

### Build

The build folder is simply the resulting static build of the client folder. It is built using the command `npm run build` from within the client folder.

### Public

The public simply contains all public / static assets used by the view. This includes the main `index.html` that react uses to render on as well as SCSS, CSS, and some minor static JS.

### Src

The folder contains the bulk of the React.js code including all tests, components, and containers that are used throughout the application.

* **api.js**

   This file contains all functions that are called throughout the React view that interface with the server API. The only dependency for this file is `axios` which makes the actual requests to the server API endpoints. All requests must have a valid JSON Web Token attached.

   The functions available through this file are:
   * getClients(query, page) - Returns a client JSON list based on an optional query and page number
   * getClient(id) - Returns all details about a specific client given their ID
   * addClient(client) - Adds a new client to the database based on the client object provided
   * updateClient(client, id) - Updates an existing client given a new client object and an ID
   * deleteClient(id) - Deletes a client based on their ID
   * addClientNote(note) - Adds a new note based on a provided note object (that includes client ID)
   * getProjects(query, page) - Returns a project JSON list based on an optional query and page number
   * getProject(id) - Returns all details about a specific project given it's ID
   * addProject(project) - Adds a new project to the database based on the project object provided
   * updateProject(project, id) - Updates an existing project given a new project object and an ID
   * deleteProject(id) - Deletes a project based on it's ID
   * addProjectNote(note) - Adds a new note based on provided note object (that includes project ID)
   * addProduct(product) - Adds a new product based on provided product object (that includes project ID)
   * addUpdate(update) - Adds a new update based on provided update object (that includes project ID)
   * addPhoto(photo) - Adds a new photo based on provided photo object (that includes project ID)
   * deletePhoto(id) - Deletes a photo based on it's ID
   * addFile(file) - Adds a new file based on provided file object (that includes project ID)
   * deleteFile(id) - Deletes a file based on it's ID
   * getTypes() - Returns a JSON list of all types
   * addType(type) - Adds a new project type
   * deleteType(type) - Deletes a project type based on it's ID
   * getRefferals() - Returns a JSON list of all referral types
   * addReferral(referral) - Adds a new referral type
   * deleteReferral(referral) - Deletes a referral based on it's ID
   * isLoggedIn() - Checks if a given user is logged in
   * login(user) - Logs a user in (attempts to)
   * logout() - Logs a user out
   * getUser(query) - Gets a specific user
   * getUsers(query) - Returns all users based on a query
   * addUser(user) - Adds a new user
   * updateUser(user) - Updates an existing user
   * deleteUser(query) - Deletes a user based on it's ID
   * getRoles(query) - Returns a JSON list of all user roles
   * getTotalVolume(query) - Gets total sales volume based on query
   * getTotalVolumeByType(query) - Gets total sales volume by project type based on query
   * getTotalVolumeBySalesmen(query) - Gets total sales volume by salesmen based on query
   * getTotalVolumeByReferral(query) - Gets total sales volume by referral type based on query

* **index.js**

   This file servers as the render point for the React app. It does not have any APIs associated with it and has React, ReactDOM, React Router, and Font-Awesome as dependencies.

   #### Containers

   This folder contains all containers that wrap the application.

* **App.js**

   The App container is the outer-most container that wraps the entire application. It is called by `index.js` mentioned above and also has no associated API, it is simply rendered to the user. All of these containers have React and ReactDOM as dependencies with some also having React Router and various others.

* **Account.js**

    The Account container is the container that wraps all account-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it.

* **Client.js**

   The Client container is the container that wraps all client-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it.

* **Project.js**

    The Project container is the container that wraps all project-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it.

* **Settings.js**

    The Settings container is the container that wraps all settings-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it.

* **Stats.js**

    The Stats container is the container that wraps all stats-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it.

   #### Components

   This folder contains all the components that get rendered within the application. All of these components have React and ReactDOM as dependencies with some also having React Router and various others. When any components are rendered, the `setActiveTab()` function is called from the props to update it accordingly.

* **Header.js**

   This component contains the Header for the application and does not have any APIs to be accessed by other components or containers.

* **Home.js**

   This component contains the Home page (after first login) for the application and does not have any APIs to be accessed by other components or containers.

* **Loading.js**

   This component contains the Loading page for the application and does not have any APIs to be accessed by other components or containers.

* **Map.js**

   This component contains the Map for the application and does not have any APIs to be accessed by other components or containers.

* **NoMatch.js**

   This component contains the 404 page for the application and does not have any APIs to be accessed by other components or containers.

* **PikadayWrapper.js**

   This component contains the Pikaday module wrapper for the application and does not have any APIs to be accessed by other components or containers.

* **TagSelectorWrapper.js**

   This component contains the TagSelector module wrapper for the application and does not have any APIs to be accessed by other components or containers.

* **ChartsWrapper.js**

   This component contains the Chart.js module wrapper for the application and does not have any APIs to be accessed by other components or containers.

* **ClickOutside.js**

   This component is wrapped around any element where you want to see if a click it outside of it (i.e. to close a menu when clicked outside of it).

* **LoginForm.js**

   This component contains the login form that is used when a user first attempts to login to the system. It makes the required API call with the user credentials to see if they are valid.

* **Client Components**

   * **Add.js**

      This component contains the Add Client page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Directory.js**

      This component contains the Client Directory page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Edit.js**

      This component contains the Edit Client page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Note.js**

      This component contains the Add Client Note page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Overview.js**

      This component contains the Client overview page (when you first visit the client tab) for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Submenu.js**

      This component contains the submenu for client-related components in the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **View.js**

      This component contains the Client view page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

* **Project Components**

   * **Add.js**

      This component contains the Add Project page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **CostUpdate.js**

      This component contains the Add Project Cost Update page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Directory.js**

      This component contains the Project Directory page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Edit.js**

      This component contains the Edit Project page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **File.js**

      This component contains the Add Project File page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Note.js**

      This component contains the Add Project Note page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Overview.js**

      This component contains the Project Overview page (when you first visit the project tab) for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Photo.js**

      This component contains the Add Project Photo page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Product.js**

      This component contains the Add Project Product page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Submenu.js**

      This component contains the submenu for project-related components in the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **View.js**

      This component contains the Project View page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

* **Settings Components**

   * **Referrals.js**

      This component contains the Edit Referral Types page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Submenu.js**

      This component contains the submenu for settings-related components in the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Types.js**

      This component contains the Edit Project Types page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

* **Stats Components**

   * **Filter.js**

      This component contains the Stats Filter Form for the application and does not have any APIs to be accessed by other components or containers. 

   * **Referral.js**

      This component contains the Stats for Total Sales by Referral page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Salesmen.js**

      This component contains the Stats for Total Sales by Salesmen page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Submenu.js**

      This component contains the submenu for stats-related components in the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Total.js**

      This component contains the Stats for Total Sales page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Total.js**

      This component contains the Stats for Total Sales by Project Type page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

* **Users Components**

   * **Add.js**

      This component contains the Add Users page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Directory.js**

      This component contains the Users Directory page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **Edit.js**

      This component contains the Edit User page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

   * **View.js**

      This component contains the View User page for the application and does not have any APIs to be accessed by other components or containers. It makes all necessary calls to the server API through means of the `api.js` file described above.

## Server

The server portion of the application contains all "model" and "controller" related code; that is, it mainly handles backend logic and interacts with the MongoDB database. It uses Node.js as well as Express.js primarily.

### Controllers

This folder contains all controller logic that interact with the associated models.

* **authController.js**

   This file contains the controller logic for interacting with Passport authentication. It exposes the following functions to the Express router:

  * login(req, res, next) - Attempts to login a user
  * logout(req, res) - Attempts to logout a user
  * isLoggedIn(req, res) - Checks if a given user is logged in

* **clientController.js**

   This file contains the controller logic for interacting with the Client model. It exposes the following functions to the Express router:

   * getClients(req, res) - Gets all clients based on request parameters
   * getClient(req, res) - Gets a specific client based on request parameters
   * addClient(req, res) - Adds a new client based on request parameters
   * editClient(req, res) - Updates a client based on request parameters
   * deleteClient(req, res) - Deletes a client based on request parameters

* **clientNoteController.js**

   This file contains the controller logic for interacting with the Client Notes model. It exposes the following function to the Express router:

   * addNote(req, res) - Adds a client note based on request parameters

* **costUpdateController.js**

   This file contains the controller logic for interacting with the Cost Update model. It exposes the following function to the Express router:

   * addUpdate(req, res) - Adds a project update based on request parameters

* **fileController.js**

   This file contains the controller logic for interacting with the File model. It exposes the following functions to the Express router:

   * uploadFile() - Runs the given file through the `multer` dependency (which filters as required)
   * write(req, res, next) - Renames the file using `uuid` and writes it to a specific directory
   * addFile(req, res) - Adds the resulting file to the database with all associated data

* **photoController.js**

   This file contains the controller logic for interacting with the Photo model. It exposes the following functions to the Express router:

   * uploadPhoto() - Runs the given photo through the `multer` dependency (which filters as required)
   * resize(req, res, next) - Renames the photo using `uuid`, resizes it using `jump`, and writes it to a specific directory
   * addPhoto(req, res) - Adds the resulting file to the database with all associated data

* **productController.js**

   This file contains the controller logic for interacting with the Product model. It exposes the following function to the Express router:

   * addProduct(req, res) - Adds a project product based on request parameters

* **projectController.js**

   This file contains the controller logic for interacting with the Project model. It exposes the following function to the Express router:

   * getProjects(req, res) - Gets all projects based on request parameters
   * getProject(req, res) - Gets a specific project based on request parameters
   * addProject(req, res) - Adds a new project based on request parameters
   * editProject(req, res) - Updates a project based on request parameters
   * deleteProject(req, res) - Deletes a project based on request parameters

* **projectNoteController.js**

   This file contains the controller logic for interacting with the Project Note model. It exposes the following function to the Express router:

   * addNote(req, res) - Adds a project note based on request parameters

* **referralController.js**

   This file contains the controller logic for interacting with the Referral model. It exposes the following function to the Express router:

   * getReferrals(req, res) - Gets all referral types
   * addReferral(req, res) - Adds a new referral type
   * deleteReferral(req, res) - Deletes a referral based on an ID

* **roleController.js**

   This file contains the controller logic for interacting with the Role model. It exposes the following function to the Express router:

   * getRoles(req, res) - Gets all user roles

* **statsController.js**

   This file contains the controller logic for pulling relevant statistics. It exposes the following function to the Express router:

   * getTotal(req, res) - Gets all project information for total sales volume based on a query
   * getTotalByType(req, res) - Gets all project information for total sales volume by project type based on a query
   * getTotalBySalesman(req, res) - Gets all project information for total sales volume by salesmen based on a query
   * getTotalByReferral(req, res) - Gets all project information for total sales volume by referral type based on a query

* **typeController.js**

   This file contains the controller logic for interacting with the Type model. It exposes the following function to the Express router:

   * getTypes(req, res) - Retrieves all project types

* **userController.js**

   This file contains the controller logic for interacting with the User model. It exposes the following function to the Express router:

   * getUsers(req, res) - Returns all users based on request parameters
   * getUser(req, res) - Returns the user information based on request parameters
   * addUser(req, res) - Adds a new user
   * editUser(req, res) - Updates an existing user
   * deleteUser(req, res) - Deletes a user based on it's ID

### Data

This folder simply contains the logic that can be used to either populate or remove sample data from the database for testing purposes. To add the data, simply run `npm run data:add` and to remove, simply run `npm run data:remove`.

### Handlers

This folder contains all handler logic used throughout the backend (server) portion of the application.

* **errorHanlders.js**

   This file contains all handlers relating to errors within the application. The available functions are:

   * catchErrors(fn) - This catches errors involved with async / await functionality
   * notFound(req, res, next) - This catches any route that is not found and serves a 404 before passing it along
   * developmentErrors(err, req, res, next) - If in development, this will show more descriptive errors
   * productionErrors(err, req, res, next) - If in production, this will reduce what is shown as errors occur

* **passport.js**

  This file is responsible for setting up everything relating the authentication dependency, Passport. No functions are available.

* **validateHandler.js**

  This file is responsible for validating all requests made to the server and ensuring that they not only have a JSON web token but that it's valid and hasn't expired.

### Models

This folder contains all the model logic used throughout the backend and by the associated controllers.

* **Client.js**

   This contains the schema for Clients.

* **ClientNote.js**

   This contains the schema for Client Notes.

* **CostUpdate.js**

   This contains the schema for Project Cost Updates.

* **File.js**

   This contains the schema for Project Files.

* **Photo.js**

   This contains the schema for Project Photos.

* **Product.js**

   This contains the schema for Project Products.

* **Project.js**

   This contains the schema for Projects.

* **ProjectNote.js**

   This contains the schema for Project Notes.

* **Referral.js**

  This contains the schema for Referral types.

* **Role.js**

  This contains the schema for user roles.

* **Type.js**

   This contains the schema for Project Types.

* **User.js**

   This contains the schema for Users.

### Routes

* **index.js**

   This file contains all server API endpoints and sends them to the appropriate controller logic once hit.
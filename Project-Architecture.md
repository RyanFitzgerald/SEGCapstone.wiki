# Overview

## Application Structure
![Overview](https://i.imgur.com/TJuLRgr.jpg)

The application is structured such that there are 2 main components: the client and the server. The client handles all interactions with the server API and when deployed, it is built and served statically to the user. The server handles all backend logic and api calls made to it.

## Server Diagram

![Server Diagram](https://i.imgur.com/ivNqplQ.jpg)

The server is based on Node.js and Express.js and handles all backend logic (specifically Model and Controller logic). When in production, this interacts with and serves the Client static build.

## Client Diagram

![Client Diagram](https://i.imgur.com/Yjku4tb.jpg)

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

The folder contains the bulk of the React.js code including all components and containers that are used throughout the application.

* **api.js**

   This file contains all functions that are called throughout the React view that interface with the server API. The only dependency for this file is `axios` which makes the actual requests to the server API endpoints.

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
   * addFile(file) - Adds a new file based on provided file object (that includes project ID)
   * getTypes() - Returns a JSON list of all types

* **index.js**

   This file servers as the render point for the React app. It does not have any APIs associated with it and has React, ReactDOM, React Router, and Font-Awesome as dependencies.

   #### Containers

   This folder contains all containers that wrap the application.

* **App.js**

   The App container is the outer-most container that wraps the entire application. It is called by `index.js` mentioned above and also has no associated API, it is simply rendered to the user. All of these containers have React and ReactDOM as dependencies with some also having React Router and various others.

* **Client.js**

   The Client container is the container that wraps all client-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it. The functions provided through props are:

   * setActiveSubTab(tab) - Sets the active class on a given navigation tab
   * getClients(query, page) - Calls the getClients() API function mentioned above and sets state based on the result
   * addToClients(client) - Adds a new client to the client state
   * removeFromClients(id) - Removes a client from the client state
   * updateClients(client) - Updates the client state for a specific client

* **Project.js**

    The Project container is the container that wraps all project-related components. It is called by the App container based on defined React Router routes. This container handles state (where applicable) for it's components as well as provides some functions to components within it. The functions provided through props are:

   * setActiveSubTab(tab) - Sets the active class on a given navigation tab
   * getProjects(query, page) - Calls the getProjects() API function mentioned above and sets state based on the result
   * addToProjects(project) - Adds a new project to the project state
   * removeFromProjects(id) - Removes a project from the project state
   * updateProjects(project) - Updates the project state for a specific project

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

## Server

### Controllers

* **clientController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **clientNoteController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **costUpdateController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **fileController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **photoController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **productController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **projectController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **projectNoteController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **typeController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **userController.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

### Data

### Handlers

* **errorHanlders.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

### Models

* **Client.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **ClientNote.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **CostUpdate.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **File.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **Photo.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **Product.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **Project.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **ProjectNote.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **Type.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

* **User.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.

### Routes

* **index.js**

   Lorem ipsum dolor sit amet, consectetur adipiscing elit. Morbi lobortis pretium molestie. Sed et nisi eu nulla pharetra lobortis in eu lacus. Etiam a velit a ipsum posuere rutrum vitae ac enim.
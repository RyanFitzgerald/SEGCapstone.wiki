## Getting Started

Before working on the server-side, you must complete the setup. To do this, first run `npm install` from the project root. This will install all server-side dependencies. 

After that is complete, open the `variables.env.example` file and insert all the required values and rename it to `variables.env`. This file is responsible for all sensitive and unversioned information; it should never be added to version control with values in it.

After this is complete, you can run any of the following commands from the root:

* `npm start` - starts the node server (production command)
* `npm run watch` - concurrently runs nodemon and the client server
* `npm run data:add` - adds test data
* `npm run data:remove` - removes all data (WARNING: this removes data and cannot be undone)
* `npm test` - runs the mocha server-side test suite

## General Information

The server-side (API) runs on `node` with `express` and is responsible for all manipulating and handling of data and returning said data to the client-side when requests are made for it. The server-side is a collection of controllers and models, which are described below. It also has a test suite that can be run.

## Workflow

The general workflow for the server-side is the following:

1. Client-side makes request to API endpoint
2. Server-side checks against routes
3. If a route doesn't match, serve 404
4. If a route matches the request, call the controller functionality tied to it
5. Get all necessary data based on request and route hit
6. Return data back to the requester (client-side)

## Adding Functionality

To add new features, this general process is followed:

* Check if the needed model exists
  * If so, skip to next step
  * If not, create the new model
* Check if the needed controller exists
  * If so, skip to next step
  * If not, create the new controller (Controllers should correspond to models)
* Add the new API functionality to the required controller
* Check if the necessary route exists
  * If so, add the new functionality as additional middleware on the route
  * If not, create a new route corresponding to the new controller (NOTE: you must import the new controller if not already imported)

All new functionality should have associated tests where possible (see below).

## Controllers

Controllers are responsible for handling and manipulating data based on requests made. The routes dictates which controller and which controller function will be used to handle the data. They make calls to the database and get data back that is then sent as a response to the original request.

### authController

This contains the API logic for user authentication.

The following API functions exist for the controller:
* `login(req, res, next)` - attempts to login the provided user based on provided credentials
* `logout(req, res, next)` - attempts to logout the provided user
* `isLoggedIn(req, res, next)` - checks if a given user is logged in

The following additional functions exist for the controller:
* `getToken(user)` - generates a JSON web token for a user so they can communicate with the API securely
* `expiresIn(numDays)` - generates expiry date for the token

### clientController

This contains the API logic for clients.

The following API functions exist for the controller:
* `getClients(req, res, next)` - gets all clients based on query params
* `getClient(req, res, next)` - gets a specific client based on an id
* `addClient(req, res, next)` - adds a new client
* `editClient(req, res, next)` - updates a client based on an id
* `deleteClient(req, res, next)` - deletes a client based on an id

### clientNoteController

This contains the API logic for client notes.

The following API functions exist for the controller:
* `addNote(req, res, next)` - adds a new client note to a specific client
* `deleteNote(req, res, next)` - deletes a client note based on an id

### costUpdateController

This contains the API logic for project cost updates.

The following API functions exist for the controller:
* `addUpdate(req, res, next)` - adds a new project cost update to a specific project
* `deleteUpdate(req, res, next)` - deletes a project cost update based on an id

### fileController

This contains the API logic for project files.

The following API functions exist for the controller:
* `uploadFile` - initialization of multer, a third-party dependency for file management
* `write(req, res, next)` - writes a file from the request to memory
* `addFile(req, res)` - adds the file to the database
* `deleteFile(req, res)` - deletes a file based on an id

### photoController

This contains the API logic for project photos.

The following API functions exist for the controller:
* `uploadPhoto` - initialization of multer, a third-party dependency for photo management
* `resize(req, res, next)` - resizes and writes a photo from the request to memory
* `addPhoto(req, res)` - adds the photo to the database
* `deletePhoto(req, res)` - deletes a photo based on an id

### productController

This contains the API logic for project products.

The following API functions exist for the controller:
* `addProduct(req, res, next)` - adds a new product to a specific project
* `deleteProduct(req, res, next)` - deletes a product based on an id

### projectController

This contains the API logic for projects.

The following API functions exist for the controller:
* `getProjects(req, res, next)` - gets all projects based on query params
* `getProject(req, res, next)` - gets a specific project based on an id
* `addProject(req, res, next)` - adds a new project
* `editProject(req, res, next)` - updates a project based on an id
* `deleteProject(req, res, next)` - deletes a project based on an id

### projectNoteController

This contains the API logic for project notes.

The following API functions exist for the controller:
* `addNote(req, res, next)` - adds a new project note to a specific project
* `deleteNote(req, res, next)` - deletes a project note based on an id

### referralController

This contains the API logic for referral types.

The following API functions exist for the controller:
* `getReferrals(req, res)` - returns all referrals
* `addReferral(req, res)` - adds a new referral type
* `deleteReferral(req, res)` - deletes a referral type based on an id

### roleController

This contains the API logic for user roles.

The following API functions exist for the controller:
* `getRoles(req, res)` - returns all roles

### statsController

This contains the API logic for all statistics.

The following API functions exist for the controller:
* `getTotal(req, res)` - returns all project sales volume based on query
* `getTotalByType(req, res)` - returns all project sales volume by type based on query
* `getTotalBySalesman(req, res)` - returns all project sales volume by salesman based on query
* `getTotalByReferral(req, res)` - returns all project sales volume by referral type based on query

### typeController

This contains the API logic for project types.

The following API functions exist for the controller:
* `getTypes(req, res)` - returns all project types
* `addType(req, res)` - adds a new project type
* `deleteType(req, res)` - deletes a project type based on an id

### userController

This contains the API logic for users.

The following API functions exist for the controller:
* `getUsers(req, res)` - returns all users based on query
* `getUser(req, res)` - returns a specific user based on an id
* `addUser(req, res)` - adds a new user
* `editUser(req, res)` - updates a specific user based on an id
* `deleteUser(req, res)` - deletes a specific user based on an id

## Handlers

The handlers directory is where helper / handler functions are stored so they can easily be imported and used / re-used as needed.

### errorHandlers

This file contains handlers relating to erroneous behaviour, such as 404 pages. The following functions are available:
* `catchErrors(fn)` - catches errors relating to async/await and passes it along to middleware
* `notFound(req, res, next)` - handles routes that aren't found
* `developmentErrors(err, req, res, next)` - shows detailed error messages when in development mode
* `productionErrors(err, req, res, next)` - shows less detailed error messages when in production mode

### passport

This folder contains all handlers needed for the third-party `passport` dependency, which handles authentication on the server-side. It attaches the `User` model and calls the passport functions `serializeUser` and `deserializeUser`.

### validateHandler

This handler is responsible for validating tokens on the server-side. It first gets the token from the request and checks if it's valid and not expired, if so, it calls `next()`, otherwise it stops the request and throws an error.

## Models

The models define all the database table schemas for the system as well as any pre or post hooks that may be needed when data is either queried or inserted. The following models currently exist for the system:

* Client - defines schema for clients
* ClientNote - defines schema for client notes
* CostUpdate - defines schema for cost updates on projects
* File - defines schema for files added to projects
* Photo - defines schema for photos added to projects
* Product - defines schema for products added to projects
* Project - defines schema for projects
* ProjectNote - defines schema for project notes
* Referral - defines schema for client referrals
* Role - defines schema for user roles
* Type - defines schema for project types
* User - defines schema for users

## Routes

All routes can be found in `/routes/index.js` which imports all controllers as well. When a request to the API is made, it looks through each of these routes and if a route matches, the associated function is run from the controller.

An example route is as follows:

```javascript
router.get('/api/clients', catchErrors(clientController.getClients));
```

This looks for a `GET` request to `/api/clients`. If one is received, it will relay the request (and associated data) to the `getClients` function in the `clientController` for processing.

## Tests

Every controller has an associated test with it and they use mocha as the test runner and chai as the assertion library. These tests can be found in `/tests` and can be run by running `npm test` from the root of the directory. These tests create a mock database / server and test all the API endpoints ensuring that the correct data is sent back on both successful and unsuccessful requests.

An example test is as follows:

```javascript
// Delete a project type
describe('/DELETE/:id type', () => {
  it('it should DELETE a type', (done) => {
    const type = new Type({
      name: 'cool project type',
      access_token: token
    });
    type.save((err, type) => {
      chai.request(server)
      .delete(`/api/types/${type.id}?access_token=${token}`)
      .end((err, res) => {
        res.should.have.status(200);
        res.body.should.be.a('object');
        res.body.should.have.property('message').eql('Deleted Successfully!');
        res.body.should.have.property('deleted').eql(true);
        done();
      });
    });
  });
});
```

The above code tests that types can be deleted properly. It first describes the test (i.e. names it) and then creates a test type and makes another request to delete it. Once the delete request is made, it waits for the response and verifies that the response contains everything it should. 
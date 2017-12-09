This page showcases all tests we have associated with our system. The testing is broken in 2 portions: client-side testing and server-side testing. The client-side uses **Enzyme** and **Jest** and the server-side uses **Mocha** and **Chai** for testing.

## Running The Test Suite

To trigger the test suites, simply run `npm test` from the server and the client directories and each respective test suite will be automatically run. Moreover, as commits are made and pushed to GitHub, TravisCI runs all the test suite as well and an email is sent should any tests fail.

## Total Bug Count

Over the course of the entire project, 65 bugs were logged. Of those logged bugs, 4 still remain. Namely:

* Reloading a page on the front-end should rebuild that route and not redirect to the home page (due to limitation with React Router and authentication)
* If you delete your own account when you're logged in, it should immediately remove the session and log you out
* You should be able to have pagination on notes, files, etc. added to projects and clients so they don't prolong the page too much if many are added
* If cache or history is cleared on the browser, you should be logged out immediately on not on next reload when the server realizes your session no longer exists (i.e. utilize sockets)

## Previous Results Summary

*Test plan last executed: November 13, 2017*

*Total Tests Run: 71*

*Total Tests Passed: 71*

*Total Tests Failed: 0*

*Total Tests Not Running: 5* 

**Client-side Tests [22 / 24 Tests Passing]**

**Server-side Tests [49 / 52 Tests Passing]**

## Current Results Summary

*Test plan last executed: December 6, 2017*

*Total Tests Run: 96*

*Total Tests Passed: 96*

*Total Tests Failed: 0*

*Total Tests Not Running: 0* 

## QA History

![QA Test Passing History](https://i.imgur.com/JnmmXkE.jpg)

![Bug History](https://i.imgur.com/OMiyS71.jpg)

## Client-side Tests [35 / 35 Tests Passing]

Client-side tests ensure that all components are rendered correctly to the client and they are seeing what they should be seeing.

### containers/App.test.js [1/1 Passing]
- should render correctly [passing]

### containers/Client.test.js [1/1 Passing]
- should render correctly [passing]

### containers/Project.test.js [1/1 Passing]
- should render correctly [passing]

### containers/Settings.test.js [1/1 Passing]
- should render correctly [passing]

### containers/Stats.test.js [1/1 Passing]
- should render correctly [passing]

### components/Header.test.js [1/1 Passing]
- should render correctly [passing]

### components/Home.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Add.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/CostUpdate.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Directory.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Edit.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/File.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Note.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Photo.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Product.test.js [1/1 Passing]
- should render correctly [passing]

### components/projects/Submenu.test.js [1/1 Passing]
- should render correctly [passing]

### components/clients/Add.test.js [1/1 Passing]
- should render correctly [passing]

### components/clients/Directory.test.js [1/1 Passing]
- should render correctly [passing]

### components/clients/Edit.test.js [1/1 Passing]
- should render correctly [passing]

### components/clients/Note.test.js [1/1 Passing]
- should render correctly [passing]

### components/clients/Submenu.test.js [1/1 Passing]
- should render correctly [passing]

### components/clients/View.test.js [1/1 Passing]
- should render correctly [passing]

## Server-side Tests [61 / 61 Tests Passing]

Server-side tests ensure that all routes, models, and controllers work as intended and that logic and data are handled correctly.

### clientController.test.js [8/8 Passing]
- it should GET all the clients [passing]
- it should NOT GET all the clients with token missing [passing]
- it should NOT GET all the clients with invalid token [passing]
- it should not POST a client with a required field missing [passing]
- it should POST a client [passing]
- it should GET a client by the given id [passing]
- it should UPDATE a client by the given id [passing]
- it should DELETE a client by the given id [passing]

### clientNoteController.test.js [3/3 Passing]
- it should NOT POST a clientNote with a missing required field [passing]
- it should POST a clientNote to a client by the given id [passing]
- it should DELETE a clientNote from a client by the given id [passing]

### costUpdateController.test.js [3/3 Passing]
- it should NOT POST a costUpdate with a missing required field [passing]
- it should POST a costUpdate to a project by the given id [passing]
- it should DELETE a costUpdate from a project by the given id [passing]

### productController.test.js [3/3 Passing]
- it should NOT POST a product with a missing required field [passing]
- it should POST a product to a project by the given id [passing]
- it should DELETE a product from a project by the given id [passing]

### projectController.test.js [8/8 Passing]
- it should GET all the projects [passing]
- it should NOT GET all the projects with token missing [passing]
- it should NOT GET all the projects with invalid token [passing]
- it should not POST a project with a required field missing [passing]
- it should POST a project [passing]
- it should GET a project by the given id [passing]
- it should UPDATE a project by the given id [passing]
- it should DELETE a project by the given id [passing]

### projectNoteController.test.js [3/3 Passing]
- it should NOT POST a projectNote with a missing required field [passing]
- it should POST a projectNote to a project by the given id [passing]
- it should DELETE a projectNote from a project by the given id [passing]

### referralController.test.js [5/5 Passing]
- it should GET all the referrals [passing]
- it should NOT GET all the referrals with token missing [passing]
- it should NOT GET all the referrals with invalid token [passing]
- it should POST a referral [passing]
- it should DELETE a referral [passing]

### roleController.test.js [3/3 Passing]
- it should GET all the roles [passing]
- it should NOT GET all the roles with token missing [passing]
- it should NOT GET all the roles with invalid token [passing]

### typeController.test.js [3/3 Passing]
- it should GET all the types [passing]
- it should NOT GET all the types with token missing [passing]
- it should NOT GET all the types with invalid token [passing]

### userController.test.js [8/8 Passing]
- it should GET all the users [passing]
- it should NOT GET all the users with token missing [passing]
- it should NOT GET all the users with invalid token [passing]
- it should not POST a user with a required field missing [passing]
- it should POST a user [passing]
- it should GET a user by the given id [passing]
- it should UPDATE a user by the given id [passing]
- it should DELETE a user by the given id [passing]

### statsController.test.js [12/12 Passing]
- it should GET all the total stats [passing]
- it should NOT GET all the total stats with token missing [passing]
- it should NOT GET all the total stats with invalid token [passing]
- it should GET all the total stats by type [passing]
- it should NOT GET all the total stats by type with token missing [passing]
- it should NOT GET all the total stats by type with invalid token [passing]
- it should GET all the total stats by salesmen [passing]
- it should NOT GET all the total stats by salesmen with token missing [passing]
- it should NOT GET all the total stats by salesmen with invalid token [passing]
- it should GET all the total stats by referrals [passing]
- it should NOT GET all the total stats by referrals with token missing [passing]
- it should NOT GET all the total stats by referrals with invalid token [passing]
Explains the development environments used throughout this project and how they are incorporated.

## Outline


1. [Deployment Process](#1-deployment-process)
2. [Branches](#2-branches)
    1. [Development Branch](#i-development-branch)
    2. [Staging Branch](#ii-staging-branch)
    3. [Master Branch](#iii-master-branch)
3. [Servers](#3-servers)
    1. [Staging](#i-staging)
    2. [Production](#ii-production)
4. [Languages and Distributions](#4-languages-and-distributions)
    1. [Front End](#i-front-end)
    2. [Back End](#ii-back-end)
    3. [Server](#iii-server)

### 1. Deployment Process

This is detailed graphical representation of our deployment process:

![DeploymentProcess](https://trello-attachments.s3.amazonaws.com/5879090b72d5d761e86540c1/794x960/a1f1cbbbfd3eee251154de9c3b3fa8fb/DeploymentDiagramUpdated_Rev2.png)

### 2. Branches

The following section will go over the uses for our branches defined for our GitHub repository.

#### i. Development Branch

Houses all of the new features/solutions under development. Developers will be pushing their commits to this branch and it wil lbe where code review is done.

#### ii. Staging Branch

Contains all of the features/solutions that are currently undergoing tests, inspections, and other software quality assurance activities. Testers and code inspectors will be performing their respective tasks in this branch. All of the features in this branch will be in use on the [Staging server](#i-staging).

#### iii. Master Branch

Encompasses all thoroughly tested features/solutions of which will be in use on the [Production server](#ii-production). This branch has the latest stable code at all times.

### 3. Servers

The following section will go over the servers. Both servers can be accessed by the customer.

#### i. Staging

This will be used to test newly implemented features/solutions on an environment that replicates that of [Production server](#ii-production). This method will show the reaction that new features/solutions may cause to the system more accurately while leaving customers unaffected by such volatile behavior (i.e. issues caused from going from a Windows development environment to Linux server). Customers can access this server in order to test and visualize the new improvements that were discussed during stakeholder meetings before they are released.

This server will have automated tests run after every merge and if completed successfully, will be built automatically.

#### ii. Production

Responsible for customer use. This will contain the latest official release of the software and will be the live, usable version. All features/solutions on this server have been thoroughly tested on the [Staging server](#i-staging).

This server will have automated tests run after every merge and if completed successfully, will be built automatically.

### 4. Languages and Distributions

The following section will go over the languages and distributions used, as well as their associated versions.

#### i. Front End

- Bootstrap : version X
- ReactJS : version X

#### ii. Back End

- Node.js : version X
- Express.js : version X

#### iii. Server

- Linux : Ubuntu distribution
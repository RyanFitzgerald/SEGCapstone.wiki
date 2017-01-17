This page contains the proposal for project for SEG4910/11 and briefly outlines all of it's important aspects.

## Outline


1. [Project Description](#1-project-description)
2. [Team Members and Roles](#2-team-members-and-roles)
3. [Project Objectives](#3-project-objectives)
4. [Expected Architecture](#4-expected-architecture)
5. [Anticipated Risks](#5-anticipated-risks)
6. [Legal and Social Issues](#6-legal-and-social-issues)
7. [Initial Plans](#7-initial-plans)

### 1. Project Description

The system being built for our capstone project aims to be an all-in-one hub for renovators and contractors. After some discussion with our customer, we found that many contractors have difficulty managing their projects and customers. They spend much of their time on tasks related to the project itself, so the added burden of managing all customer and project documents adds up fairly quickly.

With our system, we want to provide a central hub that serves as a one stop shop for everything a contractor or any other employees would require. Instead of keeping large amounts of paper records and having to go through them, they can access the site that will provide all of that for them with a single search. There would exist a central storage for all customer and project information (on the cloud), where it can be accessed from anywhere and backed up in a safer way through an easy to use interface. Although storing the information is important and one of the main tasks, the area of focus for this project is HOW individuals will be able to access the information and in what capacity. In addition to storage, the system will also be able to automatically interact with customers, such as sending invoices, updates on projects, contracts, online surveys when the project is complete, etc.

Different employees at the company will interact with the system in different capacities and therefore will have varying levels of access, for example:

- **Owner (client)** : will be able to access every portion of the system and all associated information to easily look up any topic, customer, or project that's been stored
- **Office administrators** : be able to easily look up old projects and customer information in case there is a need to contact
- **Accountants** : access project information related to costs (i.e. cost of materials, how much the customer was quoted, etc)
- **Sales** : be able to pull up information from past projects, such as client addresses (in case potential clients want to see the work in person), images of old projects, etc.
- **Installers** : be able to add notes to each customer / project file as it progresses

### 2. Team Members and Roles

#### Ryan Fitzgerald

Ryan will be taking on the role of Project Manager and Developer. He will also contribute to the design of the system's architecture as needed.

#### Cody McCoshen

Cody will be taking on the role of Build/QA Manager and Developer. He will also contribute to the design of the system's architecture as needed.

#### David Ganim

David will be taking on the role of Business Analyst and Developer. He will also contribute to the design of the system's architecture as needed.

### 3. Project Objectives

The main project objectives are to streamline the workflow for the contractor and his employees. We want to greatly reduce time spent on rudimentary administrative tasks so everyone can better spend their time elsewhere. We also want everyone to be able to access any and all information at the click of a button so that they no longer need to go through old paperwork which is time consuming.

This project will be classified as a success if we can deliver a product that the company (client) can use as a productivity tool. If we can get the company to say that our product has saved them a considerable amount of time and effort during their daily tasks, then we would be very proud of the product we built.

### 4. Expected Architecture

The expected architecture for this project is as follows: (TBD)

#### Front-End

The front-end will consist of a CSS framework such as Foundation or Bootstrap in order to ensure the website is responsive. Also, we will utilize React.js in order to help build out a single-page application (SPA). In addition, there will more than likely be multiple third-party JavaScript libraries used along the way as well in order to supplement the system and increase the user experience.

#### Back-End

The back-end will be written in Node.js as well as the Express.js framework in order to help with tasks such as routing.

#### Server

The server will be hosted on a Digital Ocean droplet or Heroku instance with the potential use of Amazon EC2 should there require larger storage needs.

### 5. Anticipated Risks

Engineering challenges associated with this project will primarily be around the storage, security, and redundancy of data. Since there will be a large number of projects stored (as well as associated data such as pictures, etc), the system will most likely require a great deal of storage. With the large storage, it will still need to be responsive and be able to performance well and in an acceptable amount of time. Moreover, since there will be addresses and personal information stored, security concerns will be a factor. Finally, since the employees will begin to rely on the system, it needs to be able to be online at all times, or at least have measures in place to plan for the rare events that it goes offline for any number of reasons.

### 6. Legal and Social Issues

There should not be any legal and social issues associated with the project, with the exception of potential legal guidelines around the storage and use of personal data (such as addresses).

### 7. Initial Plans

The initial plan for this project is to finalize our requirements with the client, then proceed with some basic wireframing. Once the client is happy with the high-level wireframes, we will begin to develop the front-end. After the front-end has been finalized, we will begin the bulk of the work, which will be the development of the back-end and server infrastructure. 
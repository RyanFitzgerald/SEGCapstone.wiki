## Project Objectives

This project was intended to help RenovAction, a full-service, Ottawa based renovation company, speed up their processes and reduce time spent on paperwork. In other words, RenovAction wanted a system that would allow them replace their paper records with digital. These paper records include their renovation projects, clients, and salesmen data. Moreover, RenovAction wanted to be able to use past projects to predict the trajectory of future projects. Finally, they also wanted any employee to be able to access the system from anywhere they had internet connection for various purposes, such as finding a project location, showing previous projects to potential new clients, and quickly looking up data on anything.

## Project Requirements

The project had a number of requirements, however some of the most critical ones were:

* The system must be secure since customer data will be stored in it
* The system must be accessible online by anyone with credentials and an internet connection
* The system must be accessible on desktop and mobile (phones and tablets)
* The system must automate processes where possible (i.e. perform calculations, statistics, etc.)
* The system must restrict viewing of data based on user role

## Evolution of the Project

The project was worked on for roughly 12 months. During this period the context in which the project was built varied given the trimester. The project evolution can be elaborated in reference to each trimester.

### Trimester 1 (January - April 2017)

This period focused primarily on gathering and validating requirements with the client. Moreover, our team focused on establishing the technologies that would be used to best meet the client's needs. This period was also responsible for the initial design of the model, view, and controller components of the system. By the end of the trimester, the system was able to add, edit, view, and delete projects / clients. Furthermore, the system was able to filter the list of projects and clients. The system by the end of the trimester was able to meet the most critical requirements for the client, which left him satisfied with the progress of the project.

### Trimester 2 (May - August 2017)

This period focused primarily on overhauling the user-interface, refactoring the source code, optimizing the design of the MVC pattern, and improving the system's deployment method. After testing the system thoroughly during the month of May, the client found the user-interface to be confusing and difficult to navigate. This led to the second revision of the user-interface, which met the needs of the client. Moreover, this trimester led to the automated deployments to the staging and production environment, which vastly improved the team's ability to receive client feedback at a faster rate. Furthermore, the project underwent design optimizations and code refactoring, after the team further studied the technologies that were used in the system. This cleanup process immensely helped the maintainability of the system and primed the system for future features that would be implemented in the 3rd trimester.

### Trimester 3 (September - December 2017)

This period focused on implementing the final core features, applying rigorous quality assurance activities, and preparing for the hand-off of the project. User authentication was one of the final core features that was implemented during this trimester. This feature required the end-users of the system to have registered accounts in order to access the system. This is important because there sensitive data that the client must protect in order to address client confidentiality and competitor reconnaissance. Moreover, the client wanted certain users to have different access rights in the system. This led to the implementation of User Roles. There were 3 roles that were used in order to determine the user access rights: _Salesmen_, _Administration_, _Super Admin_. The last core feature was the statistics feature. This feature was designed to help the client see the current trends in projects (sales volume), which can enable the client to predict future trends and plan for them accordingly. The statistics feature can show the total sales volume based of projects, the total sales volume by project type, the total sales volume by each salesmen, and the total sales volume by referral method. 

In terms of quality assurance, this trimester led to the implementation of automated tests. Since new features were being added during this trimester the automated tests helped stabilize the rate of bugs being detected. Additionally, this trimester focused primarily on the following activities in terms of quality assurance: browser compatibility, usability, security, and non-conformance issues. Finally, this trimester also focused on priming the production environment for the first official production release of the product. This was accompanied by technical documentation and a user manual that was intended to help the client transition for the hand-off.

## Technical Challenges

Various technical challenges came up throughout the process of developing the system, including:

* Establishing a logical design of the MVC pattern with new technology
  * Solution: a client directory that handles the V (view) and a server directory that handles the MC (model / controllers)
* Designing an easy-to-navigate user-interface
  * Solution: work with the client and record results. Ended up having all menus horizontally across the top of the page
* Creating effective automated tests to detect bugs earlier
  * Solution: use Chai/Mocha to test server-side functionality (i.e. models, controllers) and Jest/Enzyme to test client-side functionality (i.e. views - React components)
* Applying the best standards to pass objects as properties in React
  * Solution: see what the official documentation suggests as well as industry leaders use the technology (i.e. AirBnB)
* Learning the different querying methods from MongoDB
  * Solution: read the official documentation and experiment locally
* Learning how to relate MongoDB models
  * Solution: read the official documentation and experiment locally
* Writing compatible code across browsers (e.g. IE!!)
  * Solution: use polyfills where possible to create backwards compatibility
* Understanding Express' use of middle-ware
  * Solution: lots of trial and error as well as inspecting code from popular open-source projects
* Dealing with version control merge conflicts
  * Solution: trial and error as well as reading official Git documentation

## Lessons Learned

### What worked?
* Taking the time to properly learn and understand the technologies used in the project helped the team communicate better with one another, develop features faster, and optimize the system’s design
* Communicating daily between team members (i.e. in-person, or messaging) was very effective in advancing the project forward and for assessing the project status
* Using documented coding standards and linters helped improve the readability/maintainability/homogeneity of the code
* Creating high-level design documentation helped reaffirm our design decisions and conceptualize the system

### What didn’t work or needed improvement?

* Should have better utilize our issue tracker (i.e. Trello) in order to better track the status of bugs (e.g. backlog, in-progress, complete)
* Creating test plans/scenarios for the client could have provided quicker client feedback, instead of only letting the client test current builds during weekly meetings.
* Should have had our staging environment operational before the development phase. This would have showed the client earlier incremental progress of the project, which would have enabled earlier client feedback.
* Trying to formalize project management processes (e.g. configuration management, ticket assignments, team meetings, etc.), for our small team, led to more confusion and overhead

### What did we gain from this project?

* Ability to coordinate and share tasks with team members with varying competencies
* Learned how to use new technologies (note: “new” meaning that our team had no previous experience with the main technologies in question). The main technologies were:
  * Node.js
  * Express
  * React
  * MongoDB
  * Mocha
  * Chai
  * Jest
  * Enzyme
* Ability to manage a project while managing other non-related important tasks/projects (e.g. other university courses, or a full-time job)
* Experienced the interaction between real customers, and the various risks that ensue when developing a product for a real customer


## Achievements and Successes
* Delivered a product that satisfied the client's needs
* Developed a product with new technologies
* Successfully managed the project while managing other courses and full-time jobs
* Developed a product with only 3 members
* Maintained positive group cooperation
## System Architecture and Deployment

To see the system architecture, [click here](https://github.com/RyanFitzgerald/SEGCapstone/wiki/Project-Architecture).

To see how the system is / was deployed, [click here](https://github.com/RyanFitzgerald/SEGCapstone/wiki/Deployment-Documentation).

Screenshots of the live site can be seen throughout the [user manual](https://github.com/RyanFitzgerald/SEGCapstone/wiki/User-Manual).

## Future Recommendations
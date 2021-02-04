Summa Time




Ethan Walser
Tyler Dys
Suman Gurung

Supervised by: Professor Adams








Table of Contents

Overview.......................................................
Languages....................................................
Code Repository Organization......................
System Organization.....................................
Non-trivial Requirements...............................
Mockups........................................................
Work Policies.................................................
Testing...........................................................
Deliverance and Milestones..........................



















Overview
Summa Time is a web application that will allow users to quickly and easily track time spent on various tasks / activities. Administrators can also use the application to organize teams / groups and retrieve reports from users. This application will integrate with Discord, allowing users to easily manage their timers and tasks from within the app.

Languages
Summa Time will be written primarily in JavaScript / TypeScript, leveraging NodeJS as our backend. For the front-end, we will be using the Angular framework and HTML/CSS where applicable. Our database will be queried using SQL.


Frameworks, Libraries, SDKs, and APIs

Reactive Forms
We will be using Angular’s Reactive Forms to update the user’s time values on their dashboard.


















Code Repository Organization

Branching

Our git workflow is composed of 4 branches. While each branch may be split into separate branches, they can be condensed into a single branch.






Master
This branch will contain the most stable version of the code for each sprint. All pull requests to this branch need to be reviewed and approved by Ethan Walser before they can be merged.

Development
This branch will contain the latest stable version of the code that is currently being developed. All pull requests to this branch must be approved by one or more team members.

Documentation
This branch is reserved for all work related to the documentation of the project. 

Bugs
This branch is reserved for code that isn't working the way we intended. While we aim to write code with no errors, SCRUM tends to introduce unwanted behavior sometimes.






Zenhub
Our group will be using a standard board in Zenhub similar to the SCRUM methodology.

Icebox
The icebox is where we will have issues that are not a part of the current sprint and have not yet been worked on.

Backlog
Backlog will contain issues from our current sprint that have not yet been worked on.

In Progress
In Progress will contain issues from our current sprint that we are currently working on.

Done
Done will contain all issues in the current sprint that have been completed.

Closed
Closed is where we will have issues that are completed, but not part of our current sprint.


System Organization 

Summa Time will initially prompt users with a login screen where the user can decide to login or register an account. All users will be asked to login using Google with their Grand Valley State University email. Once the user has been authenticated, the user will access the time tracking system where they can log their times. Administrators will be able to send invite codes to students they wish to manage.

Development

Our application will be developed in our own local environments. To make all of our environments as uniform as possible, we are all going to use the same configuration files, which can be found in our GitHub repository. Each of us will run a local server to test our application. We have been provided with a Grand Valley State University web server, so we are going to use the server for our live testing.

Non-Trivial Requirements

Discord:

Discord is a VoIP, instant messaging and digital distribution platform with ~100 million active users. Discord allows its users to develop Bot accounts to add custom functionality to any server they’re invited to. We will be creating a Discord Bot to let users access their Summa Time trackers from within Discord. 

Documentation & Styling:




Mock Ups



Users will initially be greeted by a login screen that will allow them to login using their Grand Valley State University email account. Users that login as an administrator will be given different privileges than users that login as a guest. 






Work Policies

As a group we assigned roles to each other that will allow us to work in the areas that we are strongest with and wish to develop skills in. Ethan  will be the project leader and will be working using Angular to develop a front end. He will be working together with Tyler to connect to the back end. Tyler will be focusing on NodeJS and communicating with Angular and MariaDB. Lastly, Suman will be responsible for learning the workings of MariaDB and working with Tyler to connect the back end to the database.

Testing

Since we are going to be using SCRUM as our workflow methodology there isn't going to be much time or focus spent on testing other than initial setup. 


Deliverance and Milestones

Sprint 1
Set up Database


Sprint 2

Sprint 3

Sprint 4

Sprint 5
Documentation / Polishing
Sprint 6
Presentation and product submission

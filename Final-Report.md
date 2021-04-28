# Abstract

Summa Time is a web application that will allow users to quickly and easily track time
spent on various tasks and activities. Users will be able to view times logged and progress
made on projects. Administrators can also use the application to organize teams and retrieve
reports from users. Data about progress made on projects will be updated and visualized to
show administrators the work their users have been doing.

# Introduction

Before the existence time tracking apps, employers would ask employees to record time themselves, which is limited in many ways. Recording project time manually is not reliable if you do not account for interruptions such as phone calls or talks with colleagues.

In addition to showing how much time you spend on each project so that you can bill your clients accurately, time tracking apps help you keep track of your projects from one easy-to-access location, give your team quick and simple status updates, and improve productivity. According to Google Trends, the last week in April had the highest interest over time for the past year under the search term "free time management apps." It is safe to say that part of the reason for this influx is that more people than ever are working from home because of COVID-19.

Time tracking software and websites are all over the internet and are used by companies to keep track of what employees are doing and bill them for their work. More than 42% of companies in the United States use a time tracking app and that percentage just continues to rise. Studies indicate that using an employee time tracking app reduces the payroll process time by 15%-35% and it reduces total payroll hours by 10%-22%. Our application won't focus on the business side of billing however, and will be focusing strictly on tracking time spent on activities.


# Summa Time


### Angular Front-end Application

The front-end of our application was developed in Angular 11. Angular is a great because it is component-based framework for building scalable web applications. This was great for us as we wanted to develop in a component based framework with great performance. The feature we liked best from Angular is the seamless transition between web pages. Instead of using hrefs, Angular uses router links which prevents the page from reloading when accessing different pages. This makes our website look clean and high performance. 

### NodeJS

We decided to use NodeJS as our web server as after a lot of research, found it was the best if we were to communicate between Angular, a back-end application and MariaDB. NodeJS provides the proper data processing, user authentication and database interaction. This platform was necessary 

### MariaDB

We chose to use MariaDB as our database for two reasons. Firstly, MariaDB is a community driven project based on the MySQL relational database management system. We have previous experience using relational databases and SQL commands. The other factor in our decision was that it was one of two recommended database options for deploying on Grand Valley's studev server.

### Application Organization
![Database Organization](https://i.imgur.com/n9KpMFJ.png)

Summa-time uses Angular as our front-end platform to serve our users the application. The front-end communicates with our back-end end server via our Express API. The back-end application stores and retrieves data from the MariaDB database using Sequelize to be sent to the front end.

### Home Screen
![Home Screen](https://i.imgur.com/C3xOR0f.png)

The home screen is where users can submit new 'Times' to track the time they've spent on their projects. A user can click on the desired date and press the plus button to bring up the 'add time' menu.

### Project Screen
![Project Screen](https://i.imgur.com/3aQ6Low.png)

The project screen displays the total amount of time tracked on a given project in the form of a line graph. It also shows the amount of time spent by each individual on the project.

### Admin Screen
![Admin Screen](https://i.imgur.com/L3tnoSP.png)

The admin screen allows project admins to view each individual time tracked on a project, as well as manage the users assigned to said project.

### Areas of Technical Growth

The team has made a tremendous amount of technical growth this semester. Looking at things simply, the entire team learned how to use Angular, NodeJS and MariaDB and implement them into a web application. We also learned a lot of Typescript as our Angular is built on it.

# Software Engineering Code of Ethics and Professional Practice

### Principle 1: PUBLIC 

1.01. Accept full responsibility for their own work.

We have acknowledge d that each persons individual contribution for all the sprints in two ways. First, by discussing it beforehand and second, through GitHub's commits.

### Principle 3: PRODUCT 

3.08. Ensure that specifications for software on which they work have been well documented, satisfy the users’ requirements and have the appropriate approvals.

To meet this code, we have ensured that the users' requirements have been met and we have received the appropriate approvals.

3.10. Ensure adequate testing, debugging, and review of software and related documents on which they work.

This principle was addressed by properly testing all our code and different inputs a user could try to break the system.

3.12. Work to develop software and related documents that respect the privacy of those who will be affected by that software.

When addressing this principle, we made sure that the information sent between the user and the server was kept in a safe and secure place. This includes their personal information and times they logged.

### Principle 7: COLLEAGUES

7.02. Assist colleagues in professional development.

This principle was especially true for our team. Each of our team members were unfamiliar with the technologies we would be using. This required a lot of team work to accomplish our goals as we had to make sure everyone was on the same team. Everyone learned something new that became a good technical skill to carry on after graduation.

7.03. Credit fully the work of others and refrain from taking undue credit.

Throughout the semester each team member contributed their parts to the project. We all acknowledge credit where credit is due. We are proud of the code that we have produced and hope to carry these skills onward. 

7.04. Review the work of others in an objective, candid, and properly-documented way.

Considering all team members weren't completely familiar with the systems we were using, we had to view documentation on all systems. When doing this we respected the creators of the systems and implemented their systems using the knowledge they provided. 

### Principle 8: SELF

8.01. Further their knowledge of developments in the analysis, specification, design, development, maintenance and testing of software and related documents, together with the management of the development process.

I think that all the team agrees that they grew in this principles area. Getting through the entire process of developing, analyzing and documenting a web application has opened our eyes to the world of development and what it really takes to contribute to a project.

# Teamwork Reflection

Every week, the group would have two to three meetings to spend time developing together, sharing ideas and discussing life. Because of how frequent we met, it was easy to work together as a team. When we weren't meeting, there was always personal communication between group members via discord direct messaging. At the beginning of the semester, we focused on planning and how we would accomplish the task at hand. Most meetings were spent getting the correct software installed and how we would be using it together. It was then decided who would work in certain systems. For example, Tyler worked mainly on the back end doing NodeJS and Ethan spent most of his time doing front end work. This proved to be a very good system because everyone accomplished what they had at hand and most issues were dealt with. If you wish to have a successful capstone project there has to be really good communication, planning and motivation from group members to meet weekly or bi-weekly to discuss issues you are having and the progress you have made.

# Conclusion

By the end of the semester, our team was able to develop a web application that users can log times into. Admins are also able to see who is on their team and manage those group members. To do this the team utilized NodeJS, Angular and MariaDB. These systems all communicated to create a working web application. Users use the front end developed in Angular to log times. That data is then sent using the power of NodeJS and it is stored in a MariaDB database. 

### Major Challenges Encountered

The biggest major challenge that our team had this semester was the lack of knowledge in the systems we were using. The fact none of the group had ever used a MariaDB database or NodeJS really harmed the production of the team. This first part of the semester was spent just learning these systems and I feel that other groups that were familiar with the languages they had were given a bit of a head start. Although this was our biggest challenge, we overcame this by spending hours learning how to use these systems and came out with great skills.

The next major issue is the lack of man power on the team. We believe that having a fourth group member would have significantly improved our work. Bringing in someone to help manage everything that needs to be done would have been tremendous, and they could have had knowledge to share with the team about these systems. We overcame this by working harder, focusing on smaller tasks and looking at realistically what we could accomplish. 

Overall our effort through out the semester stayed consistent and we never gave up. There were many frustrating times where we would all stare at an issue and not be able to solve it, but we communicated and resolved our issues. From these issues we learned valuable lessons and we learned how we each deal with issues. This led to us growing as a team and learning the valuable skill that is debugging.

### Future Work

In order to enhance our application, it would have to be scaled. We don't believe that our application can handle a lot of teams currently so development would have to be put into that. Some features that we wanted such as discord integration would have to be implemented. We would have a team with a strong web application background extend our project into an application that could have a lot more features.

### Keys to Success 

Our team felt that the GVSU curriculum hasn't really prepared us to write a web application. We have done lots of coding in regards to Java, C and C++ but perhaps a class using C# could further enhance our knowledge in the web sphere. The Web Application Development course helped two of our three group members as the third hasn't taken it. We used that knowledge as our foundation for the project. We feel our commitment to our weekly team members and regular communication via discord helped us with our success. Staying motivated throughout the semester was difficult, but we managed to do this by getting through it together and regularly communicating. 



# Sprint 1 Report
Prepared by: Andrew Olesak, Daniel Gritters, Jacob Gonser

# Introduction
Our team is designing a mobile budget application specific to the environment of college students.  The goal is to make it as simple and easy to use by avoiding clutter and reducing the number of clicks.  The application utilizes a Google based framework with a firebase in the backend to control authentication, storage, and tracking of the application’s progress.  It is an Android native application developed in Android Studio in Java.  The following is a description of the first of three sprints.  This sprint was designed to get major components connected and working correctly so that the details of the project could be focused on later.  Without these aspects working now, progress on the project later would be difficult to keep organized.  We will reflect on the various aspects of what was worked on, what went right and wrong, what was completed, and an overview of how we feel we are progressing with the project.

# Intended Progress
### Firebase
The backbone of our application is Firebase because it is easy to learn in a relatively short amount of time and takes care of a lot of aspects of our application that we don’t need to worry about.  We wanted to get our application connected to firebase and get familiar with tools and aspects that we might be able to make good use of.  Since our application is “Google” based, having Google Firebase working for us would be extremely helpful to keep everything in sync.

### Database
Our goal for the database was to first be able to establish a connection and then be able to add and edit information.  In order to do this we planned to organize the database in the fashion described in our feasibility study in table format.  It would keep track of a single budget for a user.  While it wouldn’t be used until later, having the connection working and the structure of the database present, storing user data later would become much easier.

### UI Design
While a lot of setup procedures are going to be worked on, sometimes developers forget that the biggest overlooked aspect of applications that users interact with is the interface.  For this we want to start off simple by creating a few login screens that people could look at and give feedback for what they either did or didn’t like.  After a few iterations we should have one that is user friendly all around.  We also want to create a wireframe to see the flow of the application. By creating this the team could not only decide what the best framework layout should be, but everyone would know the mental layout which would make working on different aspects of the application later far more organized.

### Google SignIn
Google sign in is a huge aspect to be able to use from firebase because it takes care of the authentication for us which means we don’t need to worry about keeping track of passwords at all.  We decided that this would be a great option for us for security reasons and it would give our users a sense or reassurance knowing that Google is a trusted company.  We wanted to be able to allow anyone to sign in using the Google API with our application.  Firebase keeps track of sign in information as well which makes managing it a lot easier.  The basic information provided by the Google API would then be used in the database to distinguish who is logged.

# Progress Reflection
### Firebase
The setup for the Firebase account went smoothly for us.  The documentation was self-explanatory and any questions that we had we easily researched and understood.  We figured that this would be the case considering Firebase is growing so much in popularity.  Once we had the application registered we were very happy with how responsive it was.  All the application’s data can be managed right through our team’s online Firebase account.  Also, it took care of all API keys for us and included the necessary functions for us to connect.  The process went as desirably as it could have.

### Database
Connecting to the database was a little different than we had planned, but not any more difficult by any means.  Firebase not only has its own syntax for working with the database, but a different layout for the database itself that what a SQL database would look like.  Rather than tables, the Firebase database is a real-time hierarchy that works off a root like how directories work in computers.  This tree can continually be built off of and added on to however necessary.  Because it’s so dynamic and responsive, user notifications should have good response times.  Because of its layout we couldn’t set it completely up how we wanted, but we have the outer layout of being able to add users.  Once more of the application is built we will be able to grab the reference to each user directly when they sign in so we only need to work in the section of the database that is relevant to the current user.

### UI Design
The biggest issue with the UI was to keep in mind the main goal of this entire application; simplicity and ease of use. To keep the app as straightforward as possible, we set out with the goal of keeping every bit of functionality of our app within 5 clicks of one another, and even more ideally, within 3 clicks of one another. What this means is that we wanted to aim to have users able to start from any screen within our app and navigate to any desired action that our app provides, all within an absolute maximum of 5 clicks/taps/swipes. This, along with the philosophy in Mobile Development that all mobile applications should have certain user-friendly layouts, provided us with a fairly in-depth challenge.
To start, we simply sat down with a pencil and notebook and began sketching out several screens that we thought would definitely need to be present in our application. These included general things like the login screen, as well as an overview page, a history page, and a categories page. Next, we planned out what we thought each page should contain. What information should it show, and what bits of functionality should be present. At this point, we have come up with a nice, albeit very rough, draft of the general look and feel of our application (seen below).
![](http://andy.olesak.com/Wireframe.jpg)
From here, the next step was to take this draft and begin planning it out within an actual wireframing application. This allowed us to highly polish our wireframe by inserting "real" buttons, text fields, banners, etc. onto the screens, adding some color and very base level graphic design, and finally, ironing out any wrinkles within the application flow that still existed after the original draft. The currently up-to-date wireframe can be seen below.

!-- INSERT WIREFRAME PICTURE--!

### Google SignIn
Setting up the google sign in portion of the application was probably the most challenging because of how it is integrated into Firebase.  There is an API for the Google sign in alone and an authentication that is native to Firebase.  Once we realized that we needed to manage both, signing in became easy and convenient.  The API takes care of all of the redirecting for users even if they want to create a new google account within our application.  Having this process makes our app look clean and professional.  Once we were able to allow people to sign in, grabbing the unique ID assigned to each person was fairly straight forward and allowed us to authenticate and track each user.  While it was the most challenging task, it was also the most rewarding.

### Problems Encountered


### Projected Progress
##### Application Functionality
Through sprint 1 our only real goal functionality-wise was to successfully integrate Google login as well as connect to Firebase. We succeeded on both of these tasks, and are looking good on the transition into sprint 2. Our second sprint is where a lot of our application's functionality will be implemented, so getting a strong start during this first sprint was important.
##### Database

##### UI Design
We have designed all of the necessary screens for our application, as well as included outlets for all of the functionality that we are looking to implement. Buttons, screen layout, application flow, and function implementation have all been decided at least at a base level. We have a good idea of how we want our app to look and function, and so from here it is a matter of getting developing a base-level functioning app and then allowing users to test and provide us feedback.
### Update of Burn Down Chart


### Conclusion
Overall this sprint went pretty smoothly. No project ever goes entirely according to plan, and even moreso when the project contains so much material that the team knows little-to-nothing about, but there have not been any hurdles yet that we haven't been able to overcome with a bit of time and patience. The most complex bit of working with Google and Firebase has hopefully been completed, so we are looking forward to relatively smooth sailing on that end. Additionally, we have all been slowly figuring out how to handle issues with Github that most teams inevitably run into. As the semester progresses and we add more and more complexity to our application, we recognize that the challenges we will face in the upcoming sprints will likely be more difficult than the ones we have faced as of now, but we believe we have given ourselves a solid foundation to build off of.
## Overview
Our startup project is a mobile budget application for college students.  It will include an array of new concepts to every member in the group which will allow us to grow and feed off each other's intuition.  By utilizing Google sign-in, usability prototype testing, Database services to track spending, and API's to link up to bank accounts our application will offer users a simple and easy way to manage their finances.

## Languages
We will be using either JavaScript or Java for our project.  Since none of us have experience in mobile development, we decided it would be a good idea to try out two common ones to not only get a better understanding of how the process works as a whole, but what advantages each individual approach offers.

## Frameworks/Libraries/API's
For the Android native route we will be using Android Studio because it offers a clean way to not only write and test the Java back-end code, but create user interfaces very easily as well which can be very effective for user testing.  It also has a built-in virtual machine for testing how the application will work on the specified device whether, that be a smart phone or tablet.  The application can be imported locally to your phone for the most realistic testing as well.

We decided not to go with the react native route, but it still would have worked. We started a quick project and got a basic form on the main page. We weren't happy with the time it took for the server to process the changes to our saved files and display the new output, which means it takes a long time to test things out. This is made worse by the fact that we would be learning this language so everything we would be doing is testing. Creating user interfaces was similar to CSS and you mix in the JavaScript code into the formatting code. Multiple screens is handled by a navigator, and the idea of components was rather compelling. Components are basic building blocks that can be made into larger building blocks. These would be very nice for creating our budget sections which could all be different variations of a single component.

## Code Repository
Our repository operates with only two branches: Master and Develop.  The master branch will be our production branch and will always contain something that works regardless of whether it is complete.  The development branch contains any code that is currently being worked on.  Because we are a group of three, it is not necessary to have many branches because simplicity is always best. Only code that has been thoroughly tested can be pushed to the master branch.  Weekly reviews will ensure correct code and peer assessments.

## Database
The database will not only be able to store the budget information for a single time period, but allow for the adaptability to extract transaction information from previous budgets.  While this structure is subject to change, the database will be able to store income, budgeted expenses, individual transactions, categories for those transactions, and time frames.  The follow is our planned database layout.
![](http://andy.olesak.com/Database.png) 

## System Organization
The user will start out by downloading our app off of the play store. Once they have the app downloaded they will be prompted to log in with Google which means we have to have contact with Google servers. Depending on the route that we go, the user will either have a default setup of different budgeted areas and have to edit the amounts, or they will be given nothing and then walked through the setup process for a more custom budget. These different settings will affect how the back end works and interacts with the SQL database. All data will be stored in the database and users will be recognized by their google accounts. There will possibly be an option for pulling bank transactions which will obviously have to communicate with the bank servers. The layout is shown below in Figure 1.

![](http://andy.olesak.com/Layout.png)

Figure 1: System Structure


## Development Environment
The Android native application will be created using Android Studio with a Java back-end.  The IDE offers a nice easy to use extension for creating interfaces for users.  Prototyping with realistic users will be conducted to ensure that the application is fundamentally simple to understand, follow, and use overall.  A few rounds of user testing with changes from user input should allow for an optimal user experience.  An example of a possible homes screen layout can be found below in Figure 2.

![](http://andy.olesak.com/PrototypeOne.png)

Figure 2. Prototype Home Screen

If we had chosen React to build this app, we could have chosen our own text editor to do our work, i.e. Visual Code, Sublime, VIM, etc. Once React and NPM is installed, we could start up a npm server in our working directory that would read the code. To display the code on a phone, the phone had to be on the same connection then use the QR code to connect to the server. Once connected, the server would send the phone everything it needed to run the app. When we started, it was rewarding to see the changes on a real phone; however, it took a fair amount of time to update from the server to the phone because the server had to recompile the code then send it over the connection.

## Division of Labor
We are splitting up our project into back end and front end. Since Dan has been working with user interfaces for most of the summer, he will be putting that together. That shouldn't take too long however since we are using android studio which will just be dragging and dropping. The back end is split into various large components and will be divided between Andrew and Jake. We were thinking that Andrew would take control of the database and Jake would take care of logging in with google. This means there will be a little overlap with Jake working on the front end login page, but Dan will also start working on different back end projects when he finishes the basic UI.

## Deliverables and Sprint Plan
### Sprint 1
Mobile Development Research: React vs Android Native

Login with Google/Custom Account

Create Database either on MySql Server or Google

Connect to Database/Storage

Prototype login and home screen with test subjects

Create Login Screen Interface

Create Home Budget Interface

### Sprint 2
Allow user to add income

Allow for the creation of Budget Categories

Make categories deletable

Allow for input in each category

Allow for set time period of each budget section

Add Default categories that are removable

Add input for individual expenses in each category

### Sprint 3
Save previous budget's data

Ability to compare spending over time

Easy to view chart/graph for spending history

Graph - budgeted vs spending

Add lock, rollover, and free types for each category

Export a budget history

Ability to edit individual budget categories without affecting total budget
Allow for unspent money in category to be added to another category

Tap into Card/Google Pay API

Fingerprint authentication

## Work Policies
We plan to meet at least once a week for go over our project and share what we have worked on and what we are moving to. This will keep everyone up to date and hopefully avoid merge conflicts. As mentioned before in our code repository section, we will be developing in our develop branch and will only push working code to the master. Code can only be deemed working by the consent of another developer. We won't require both developers to see the code just in case someone is on vacation or is otherwise not available. We will however require at least one person to review the code to make sure that we are only pushing clean and working code. 

# Sprint 3 Report
Prepared by: Andrew Olesak, Daniel Gritters, Jacob Gonser

# Introduction
Since we have a fully functional budget application from sprint 2, the new goal is to fix any existing bugs in the application, spruce up the user interface, and add additional features.  The last sprint consisted mostly of adding necessary features to the application while sprint 3 is more about making the application more usable and unique.  With the ability to store and view previous budget histories, move money around between categories, and have ease of use with an improved UI the application will provide a full budget management experience. 

# Intended Progress
### Budget Features
Since we didn’t get to implement the functionality to set a budget time period from sprint 2, we wanted it to be one of the first aspects worked on in sprint 3.  After this quick addition, the rest of the features can be implemented to give the process a more production feel to it.

### History
In sprint 3 the application will be able to store previous budget histories for the user behind the scenes.  This process will occur when the user logs in and there is no history for the previous month.  This way it doesn't matter when the user logs in.  The history will still be stored for them.  Creating a copy of the current budget may take some time though.  The tree of data may need to be recursively traversed to store everything unless a better solution can be found to copy the data through a Firebase method.  These budgets will also need to be organized within the database with a label of some kind such as a Date Time stamp to track when each budget occurred.

### Category Functionality
In order to help users stay within their budgets while allowing some flexibility, we want to add the functionality to assign a lock to each category.  This lock would signify whether the budget for a category could be altered with another category.  The concept of this feature is that one category’s budget could be raised to account for unexpected extra spending while another’s is reduced by the same amount.  This way a user can remain under budget in the category and leave the total amount budgeted amongst all categories untouched.

### Sign Out Functionality
We wanted to give users the ability to sign out of their account if they so desired. this allows users to keep their information more private and safe if they choose to sign out after every session, and additionally grants the ability for multiple users to be able to use the same device to manage their budgets. It is also a requirement of applications that utilize Google Services according to their Terms of Use. Making sure that we follow restrictions and guidelines within the Android development community is exceptionally important for app success and longevity.

### Export A Monthly Budget
We wanted to have the ability for a user to export a specific month's budget. The plan was to allow the user to choose from any month in which they had a budget, and then export all of that month's information into a .csv file that the user could then transfer to their computer/laptop and examine more closely in applications like Microsoft Excel.

### Updated UI
We wanted to change the UI in such a way that the information would actually pop instead of having to identify what a field was then search for the corresponding label. We wanted everything to be self-explanatory and quickly understandable. We planned on changing the looks up the transaction lines as well as the budget lines. We also wanted to add a visual queue as to whether a person is doing good or bad in a specific category. We wanted this displayed in color, red for if your category is behind and green for it is ahead(grey will be even). Finally, we wanted to be able to have statistics and visual graphs so that the user will be able to see how well they are doing in this months budget compared to the previous months.

# Progress Reflection
### Budget Features
After hearing some user feedback about what they would like in a budget application we decided to do away with users being able to set the time period and have it predefined to a monthly budget.  This makes it easier for both the programming aspect and the user because it is one less item needed to be configured.

### Database
One of the features added that seemed like it would take some time to complete was to save a budget to the history section of the database.  This required creating a copy of the current budget’s data along with computing extra values for reporting and comparisons later.  While this appeared to have a descent amount of logic attached to it at first, the built in Firebase library has a feature to copy a section from the database and place it anywhere else for storage.  Adding in the logic for only copying a budget was a little tricky as well because it would only copy when the user logs on.  However, Firebase offers another great tool that allows you to check to check sub-nodes of a database reference to see if a node exists.  By utilizing the original database call to test if the previous month has a node for budget history, we can easily update it regardless of when the user logs on.

### Sign Out
The sign out functionality was completed and works great. There were some unforeseen roadblocks that made the development process take longer than expected, but by the end of the sprint, the user has the ability to sign out of their account and be brought back to the main login page. As an additional side effect from this feature, the application itself got a navigation flow revamp and now uses much less device memory and handles data and screen transfers much more gracefully.

### Exporting
Unfortunately, we were unable to successfully integrate the ability for a user to export a budget. We saved this portion until late in the sprint because we had predicted it would be a relatively easy piece of software to develop. Unfortunately, the fact that the other goals for this sprint took longer than we thought as well as the fact that the exporting itself ended up being more difficult than anticipated, resulted in the exporting not being complete for this sprint.

### Code Organization
With so many features to add from sprint 2 keeping code organized was becoming less structured and harder to maintain as more was added.  To help keep the project organized we began storing each category’s data in an object that can perform operations on each aspect of the category.  By keeping all category objects in a list within the home page logic, we were able to reduce the size of this file and separate out unrelated logic to a more appropriate location to be executed.

### Updated UI
All of the major goals were hit except for the goal of having the graphs inside of the app. The UI feels a lot more defined than it used to be, however there was no major structural changes such as screen swiping. The goals that accomplished this were the color coordinated indicator for categories (on track or off track) and also many small changes to the overall layout including the line items. The graph was dropped because there was not enough time to refine the new page for the graph. It was looked into and decided that we could get a graph up and running but that would probably be the only thing we had on the screen making it feel unfinished and out of place. 

### Home Screen
![](http://www.cis.gvsu.edu/~olesaka/Sprint3Screenshot.png)
### Transactions Screen
![](http://www.cis.gvsu.edu/~olesaka/Sprint3Screenshot2.png)

# Problems Encountered
### Database
When adding the features of sprint 3 to the application, we had an issue that two transactions on the same day for the same category with identical messages would cause a crash.  This was because we were using the current date as a node and the transaction message as the key in a sub-node.  To avoid this from happening we use a datetime stamp instead so that each transaction still has a date associated with it and we don't have to worry about the application crashing for duplicate messages.  While it adds a little more data to the database, it was an optimal solution.

When storing previous budgets under the history section of the database we had a problem where it wasn't storing them in order.  Our label for each was the month name followed by the year.  However, Firebase doesn't order based on when items are added or removed, it orders alphanumerically.  To fix this problem we utilized our datetime stamp system again by starting with the year followed by the month number.  This way the budget Id's count up and the most recent budgets are the first to appear.  Keeping our convention of using datetimes as identifiers for organization was a good choice for our team and help keeps the organization within the database consistent.

### Signing Out
When we originally began developing the app back near the beginning of the year, none of us had any experience or knowledge about how mobile applications should work, including navigation flow. Therefore, we designed our app in such a way that we never would reuse activities that could be reused nor destroyed activities that were no longer needed. This resulted in an Activity Stack in our application that would continuously grow in size because of inefficient data handling. We developed this process early on in the year and just kind of forgot about it because it never really caused any issues until now.

In order to sign out a user, the Google Services and Firebase signOut() calls must be made within the same activity that created them, in our case, the Login Screen. However, our sign out button is located on our Home Page Screen, because it doesn't make much sense to put a sign out button on a screen meant for logging into the app. What this means is that our Home Page must send information back to the Login Screen in order to successfully log out of the user's app account. However, in our original navigation flow, we had Home Pages being recreated from other activities than just the Login Screen, and if you attempted to sign out from any of the Home Pages besides the very original Home Page, it would fail. This issue forced us to redesign how the application worked, and we fixed the inefficient Activity Stack issue.

Our app now only contains an Activity Stack of up to three screens, whereas before the Activity Stack had no potential maximum. the old design could continue to create screens until the device ran out of memory and force shut down our application. Our new design guarantees that only a single Home Page is ever used, and that Home Page's parent will always be the Login Screen meaning that our sign out will now always correctly work, and as a bonus our application no longer has a memory leak.

# Projected Progress
With limited time left in the semester, there is still a small window of opportunity to continue to add or finish up features on the application.  Aside from small adjustments between now and the end of the semester, the longevity of the project has qualities that would make it a true production level app.  These features include the stretch goals that we didn't have time to complete such as fingerprint authentication and tapping into the Google Card/API.  More short term though would be implementing the smaller scale features such as the graph for comparing previous budgets.

# Update of Burn down Chart
![](http://www.cis.gvsu.edu/~olesaka/BurndownSprint3.png)

# Conclusion
We weren't able to get as much done as we wanted, but still managed to improve the applications functionality and usability.  Since sprint 3 incorporated more intricate features that took more time than planned the shorter time period was a restraint and prevented us from progressing as much as we wanted.  While there is still time to complete more tasks, it may not be enough to implement everything.  However, the improvements we made did add character to the application and give it a more professional look overall.
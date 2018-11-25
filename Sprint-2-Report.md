# Sprint 2 Report
Prepared by: Andrew Olesak, Daniel Gritters, Jacob Gonser

# Introduction
While the first iteration of our project was to get everything connected and working in its simplest form, the next step is to build off each baseline to create a simple, but fully working single time frame budget for a user.  This includes creating categories and budgets for each along with individual transactions.  Interactive elements exist as well such as total income, total budgeted amongst categories, amount spent, and amount remaining.  These allow the user to manage their budget at a high level while viewing transactions for each category allows for a more in depth look at individual expenses.  The progress of this sprint is documented below to understand what went right and wrong along with how close we are to staying on track with our projections.

# Intended Progress
### Database
A large portion of sprint two involves interaction with the real-time database.  Because it is a hierarchical layout, the organizational aspect couldn’t be fully completed in Sprint one and will need to be completed progressively as the application gets built.   More intricate forms of reading from the database will need to be accomplished as well especially as more user data gets written to it.  This could be slightly difficult because all calls to the database run asynchronously so the data can only be used inside of the call to the database and not outside like normal.  Keeping this organized will be the key to having an easily maintainable database to work with.

### User Interface
The other major aspect of sprint two is creating the user interface.  Programming in android studio is new enough which means that creating an extensive layout will present a challenge.  Aside from buttons and text fields, we would like to create a nice-looking interface with scroll view.  That means more research will need to be conducted so that we can use more intricate forms of user interface objects.  We also have to decide on how we will navigate between home screen and the individual category overview. We were thinking that we could either link the scrollview items to their respective overviews, or have a 3-page swipeable screen, one of which would be a category overview where you could select the desired category.  The biggest concern we have is the ability to add objects to the screen dynamically since we would like to project rows of data for category information and transaction history.  Up until this point we have only added items statically in XML, so programmatically adding items should not only be a good learning curve but result in a responsive user screen.

### Front-end vs Back-end
The combination of using both the front-end and back-end together effectively is another part of sprint 2 that we would like to go smoothly.  With multiple components on each page, proper variable naming will be key to understanding the full scope of the project.  A piece that could be difficult to get working how we want is the exchange of data between the two.  Every dollar amount will be of type string and these all need to be converted to doubles and integers when they are retrieved for calculation.  Then, they will need to go back to strings with the dollar format.  Avoiding runtime exceptions and null pointer errors will be a major goal in the scope of interacting between the front-end and back-end.

### Single Budget
The high-level goal of sprint 2 is to create a fully working single budget application.  This application may not be the most glamorous thing to look at, but its functionality will allow anyone to track their expenses against a budget and interact with the application dynamically.  Major features include creating custom categories, ability to delete a category, default categories for new users, input for income, input for transactions, ability to view all transactions, and total budget data statistics on the home screen.  We would like to link all these aspects together for a low-level, but fully functioning budget.


# Progress Reflection
### Database
Since the database had to be developed as the project was built, organizing the database was slightly difficult, but maintainable.  Once we understood that adding anything new to the database could affect how we are accessing other aspects, our approach became much smoother.  Overall, we were able to successfully build our hierarchical database and interact well with it.  Since we had to add items to the database as we included them in the project the database continually got deeper with data.  Extracting all this information at first to refresh the home page was fairly straightforward, but when all components were completed, our refresh method needed to be broken up into many sub functions just so that everything was readable. 

### User Interface
While the user interface is functional and looks pretty good, we had hoped to spruce it up a little more than we were actually able to.  However, final touches can easily be made later.  We were happy with some of the language aspects that we were able to utilize to make our application more dynamic.  The scroll view for categories was probably our best discovery along with the input dialog boxes when entering in data.  These boxes defaulted to the correct style of input depending on what the user wanted to enter.  Monetary amounts for example showed only numbers as input. We decided to navigate between screens through each category on the home screen. This will allow us to keep a flat structure for navigating our app, so as not to confuse our users of their location inside of the app. Overall, our user interface progress was good considering that we did hardly any of it in sprint 1, and our back-end organization of it was laid out very nicely and will contribute to the extendibility of the project.

### Front-end vs Back-end
Interacting between the front-end and back-end components went smoothly for the most part.  There were a few hiccups here and there but identifying static UI items programmatically was straight forward.  When we had to connect to dynamically created items it was a little more challenging.  Since any function that interacted with the database needed to be run asynchronously, it was hard to always get references to UI objects to update them.  Using object identifiers, we were able to eliminate much of these issues and overcome any major obstacles.  The other piece that we did well with was switching between string numbers on the UI and double values to do calculations with.

### Single Budget
We would consider our goal of creating a single budget a success.  Our application could be used by the average person to track and manage the financials at a base, but functioning level.  While the project is not complete, programming actual budgeting features really made it come to life.  The only aspect that we ran out of time for was allowing the user to select the time period of each budget such as two or four week intervals.  Other than this, the overall budget application is progressing nicely with the need for only a few touch ups here and there.
### Home Screen
![](http://andy.olesak.com/Homescreen.png)
### Transaction Screen
![](http://andy.olesak.com/Transactionscreen.png)

# Problems Encountered
We had a few issues with updating our database. When the database was updated, the accounts had to be remade otherwise their database entries would no longer be up to date. This wouldn't have been that bad if the data had just been missing or related fields to the new data wouldn't function correctly, but this actually resulted in crashes that blocked us from logging in. This took a little bit to debug. Another problem we encountered was having our SHA-1 keys enabled for the Firebase account to recognize our computers. The error that resulted was once again not very helpful, just like when our google-services file was missing. The fix was as easy as pasting our SHA-1 key into the Firebase accounts recognizable SHA-1 key field.

### User Interface
Because items on the UI are placed positionally, when one is changed dynamically it can affect how other objects appear which we don’t want.  On multiple occasions we had issues where this was happening and they sometimes took a while to fix because the issue was either hard to recreate or find a possible solution.  Creating containers separately and then adding them onto the same activity was how we started to solve these reoccurring issues.

# Projected Progress
We fulfilled the major milestones that we set for ourselves. We have have a fully functional budget app just like we had anticipated; however, the functional UI that we got working for sprint 2 was not as refined as we had envisioned for this sprint. This is not a major setback by any means since the final sprint is for sprucing up the UI anyways as well as adding additional features. Overall, we are on course for Sprint 3 and look to be able to get the major goals we set accomplished. If the UI continues to be this difficult, we could see there having to be cutbacks in the minor features of Sprint 3 so that we have more time to refine the UI.

Sprint 3 will consist of advanced features of the application such has storing budget histories and comparing data between.  Included will also be the ability to manage budgets by allocating money in various areas between budgets.  Finally, we have two stretch goals of using fingerprint authentication and tapping into a bank API so categories automatically get updated.

# Update of burn down chart
![](http://www.cis.gvsu.edu/~olesaka/BurndownSprint2.png)
# Conclusion
It was a little bit of a daunting task to be able to get the budget up and running by the end of this sprint but we got it done. We hit some hard spots with some of the database layout and adding dynamically to a scrollview while maintaining references to the buttons contained in the xmls, but we pulled through with a functional product that was a little less pleasing to the eye than we expected. We are on course for Sprint 3 and looking forward to what we can get this budget to do for us and get it to look like.
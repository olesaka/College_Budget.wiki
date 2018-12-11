# Jacob Gonser's Journal
--------------------------------------

### 8/30/18 (0.5 hours)
Started my development journal and linked my github.

### 8/31/18 (1 hours)
Team Meeting to develop the Prospectus due on 9/5.

### 8/31/18 (1 hours)
Worked on the Prospectus, added in my personal experience/expertise as well as several ethical issues and the summary of the project itself.

### 9/13/2018 (4 hours)
Catching up to Andy and Dan. Installed Git and Android Studio onto both laptop and desktop. Refreshed myself with git using Andy's Wiki. Cloned repository and opened the Android Project in Studio. Beginning "work" in Studio, attempting to gain familiarity with the basics. Playing with layout .xml's and browsing the .java files.

### 9/14/2018 (1 hours)
Meeting with team to discuss feasibility report. Made final decision to stick with Android Studio for the project. Helped Dan catch up in that regard since he had been playing with React Native.

### 9/16/2018 (2 hours)
Spending more time in Android Studio. Watching Hello World project tutorials on YouTube. Working on and editing Feasibility Study.

## 9/17/2018: Beginning of Sprint 1

### 9/21/2018 (1 hours)
Team meeting. Started the process of pulling Andrew's new project and resolving errors. Currently won't build, but Dan figured out the solution, will integrate later.

### 9/26/2018 (2 hours)
Continued attempt to build and run project. Dan figured out a few helpful tricks that I followed, and with a bit more fiddling on my end, I got the project up and running.

### 10/2/2018 (3 hours)
Starting the wireframe. Basic layout for each page, page-to-page flow. Hand drawn for now, will make it official once everything is agreed to.

### 10/3/2018 (1 hours)
Team meeting to nail down the wireframe. Good ideas all around, successfully came up with a plan of action for page flow and general page layout for every page. Will begin to draft a presentable version for presentation.

### 10/4/2018 (.5 hours)
Set up general outline for Sprint 1 Report. Now it's a simple matter of filling in the blanks.

### 10/6/2018 (5 hours)
Polishing up the wireframe using actual wireframing software (moqups) instead of pencil and paper. Making any last minute revisions to the wireframe as I notice gaps in functionality/convenience.

### 10/7/2018 (2 hours)
Finishing up final touches on wireframe. Writing Sprint 1 Report.

## 10/08/2018: Beginning of Sprint 2

### 10/28/2018 (2 hours)
Got the app correctly working. Dan figured out that we each need an SHA-1 key in the database in order to access it successfully

### 10/29/2018 (4 hours)
The app broke for me. Spent about 2 hours attempting to fix, but was unsuccessful. Spent the rest of the time improving several files as well as merging a conflict in transaction_line.xml that was caused by Andy and I both committing it as a new file within 15min of each other.

### 10/30/2018 (3 hours)
got app running in emulator temporarily. No clue what's making it fail. I was able to create a dialog box for adding transactions to categories. Has a description text input (currently does nothing) and an amount decimal input (adds new transaction to database with correct category and input amount).

### 11/04/2018 (2 hours)
Worked on sprint report.

## 11/05/2018: Beginning of Sprint 3

### 11/06/2018 (4 hours)
Having tons of issues with Android Studio and running the app. Emulator and phone will not run the app at all. I have tried clearing AS' cache, made sure AS was fully updated including all drivers being used, I fully uninstalled and reinstalled AS, entirely removed the project from my computer and pulled all fresh files from GitHub, and nothing has worked.

### 11/07/2018 (2 hours)
This is horribly frustrating. After reinstalling AS for the second time, AS seems to be incorrectly reading file contents. For example, I tried to open and look at AndroidManifest.xml and when the file opened in AS, part of the contents of Category.java appeared. This is happening with several files. When I open the files from the Windows' File Explorer using Notepad++, the file contents match what I would expect them to be. I'm clueless about anything that's going on, and all I seem to be doing is breaking things further.

I have gotten hooked up with an Android tablet that I can use for development. Will arrive tomorrow, I'll attempt to run the app on it as a last ditch effort.

### 11/08/2018 (3 hours)
More of the same. Got the tablet and as I suspected the app didn't work. This fully confirms to me that the issue lies with either my computer, or some sort of setting in AS that has gotten changed somehow (not mentioning the file loading problem).

I have taken videos of all 3 devices failing to run the app, as well as the incorrect file loading to show Dan and Andy. If I can't figure out anything by the end of the weekend, I will just have to start using the CIS labs to develop in and hopefully things will work for me there and I'll just live in Mackinaw for a couple weeks.

### 11/09/2018 (2 hours)
Team meeting to get myself back on track, as well as determine the goals for the sprint as well as the jobs each of us will be responsible for.

Did some brainstorming with Dan and Andy about some of the possible reasons my app crashes. Did a couple of them during the meeting, and tried the rest when I got back to my desktop after classes.

### 11/12/2018 (4 hours)
Fully set up development environment on family desktop. App on tablet and Android Studio bugs that I had on my own machine seem to be gone for now. Added a Sign Out item to options, as well as a SettingsActivity to the Settings option. activity_settings.xml contains an "Export..." option as well as a "Dark Mode" switch. However, everything is currently nonfunctional except navigation to the Settings page itself.

### 11/16/2018 (2.5 hours)
Starting work on the sign out functionality for google sign-in. Currently does not work correctly, crashes when "Sign Out" is tapped, but I think I'm close. Might have Andy take a peak since he is far more familiar with google sign in services.

### 11/17/2018 (3 hours)
Started on the Budget Overflow logic. The idea is that we want to offer a system where if someone is going to go over budget in a particular category, they can have the option to pull some funding from another category in order to prevent surpassing the original category's limit. I integrated the logic that handles properly calculating the amount of excess spending, and gives the user the option to choose from all or only a single unlocked category to pull from. I still need to add logic that will prevent Category 1 from pulling money out of Category 2 and sending Category 2 past budget. I also need to integrate the option for the user to not pull from any category and simply allow the budget to overflow.

### 11/18/2018 (2 hours)
Added the functionality that was missing from above. Currently a bit shaky because of how transactions are stored in the database, but I'm hoping Andy can relatively easily fix that issue.

### 11/21/2018 (1.5 hours)
Looking at the sign out issue again. Trying to figure out ways to call both the FirebaseAuth's and GoogleSignInClient's signOut() methods in such a way that the app doesn't crash. My original attempts were based in calling the methods within the HomePage activity throughout different parts of the activity's final steps before ending. This included calling the signOut()'s and then finish(), placing the signOut()'s within onDestroy() which is called by finish(), and a few other shots in the dark.

My research today has led me to believe that I should not be calling signOut() in the HomePage activity. I should either be calling them within the MainActivity (which is where FirebaseAuth and GoogleSignInAuth were originally created) or within the User object (where we place the two Objects before transferring them to HomePage). I will try both potential solutions tomorrow, unfortunately I am unable to sit down and do any programming today.

### 11/22/2018 (2 hours)
Success! The solution ended up being to send a boolean result back from the HomePage to the MainActivity upon calling HomePage's finish() method, and then reading that boolean within the MainActivity and if true, calling the signOut() methods inside MainActivity.

### 11/23/2018 (4 hours)
Not quite as successful as I thought. Our app navigation was set up incorrectly and caused issues when attempting to sign out. I spent some time figuring out exactly what was wrong, and I restructured the app navigation and saved almost all functionality. The only thing that broke is that now the HomePage does not update its displayed information when a change is made inside of a Transaction screen. I have set up everything needed to fix this issue, the only thing remaining is actually accessing the database and updating the HomePage accordingly. I have asked Andy if he can take care of this since he is the database guru, but if he is too busy with his own stuff, I will look into it myself. Until I hear from him, I am done with this and will move on.

Additionally, transferred all of the code that was written for the Export functionality from HomePage into Settings. Will begin Export as my final bit tomorrow.

### 11/24/2018 (7 hours)
Fixed several small UI issues (deleted unused button, lined up elements neatly, etc). Discovered a flaw where the app would break horribly if turned into landscape mode, so I locked all of the screens into portrait. Discovered and fixed a bug where the app would crash if you tapped the device's back button to try to go from the Home Page to the Login Screen.

Bunch of work on Exporting. I am completely stuck. I cannot figure out a way to allow the user to choose what month to export and then feed that data to database in order to get the budget and export it to a csv. When I put all of a user's stored months into an ArrayList in order to display them within a Spinner, said ArrayList behaves as if it were empty no matter what I do. I cannot extract data from the list because it acts as if it were completely empty. The worst part is that it can correctly populate the Spinner, but nothing else works. Using .isEmpty() returns true, using .size() returns 0, and attempting to call .get() results in an OutOfBoundsException.

Without a way for the user to choose a single month, the only plausible solution would be to export a user's entire history, but I don't believe that to be desired or practical.

### 11/25/2018 (2 hours)
Looked a bit more into Exporting, but it just doesn't seem viable to complete by tomorrow, and we have to get the report, presentation, and poster set up and ready to go.

Worked on my portion of the sprint report. Read over everyone else's for grammar/spelling, and proofread the poster and powerpoint.

### 12/09/2018 (2 hours)
Cleaned up the code base. Removed unused files/code, added comments throughout files to keep things easy to read and organized.

Added my portion of the Teamwork Reflection to the Final Report

### 12/10/2018 (1 hour)
Added a hefty chunk of the main body into the Final Report

## Total: 77 hours
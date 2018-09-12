# Git Commands
### Instruction for setting up your local repository along with learning the basic git commands you'll be using

1. First, download and install Git on your computer
2. Open Git Bash and type "$ git config --global user.name "John Doe"" and use whatever name you want.
3. Then type "$ git config --global user.email johndoe@example.com" and use the email associated with your github account
4. Now that we have Git install and ready to go, Move into the directory where you want to manage the project on your computer.
5. Type "$ git clone "URL"" where the URL is the url to the repository.  This can be found by going to github, selecting "Clone or Download" and copying the given link that shows up.
6. This creates an entire copy of the remote repository on your computer and will be your local repository.
7. Type "$ git checkout Develop". This will move you into the develop branch which is where you will be doing all of your work. 
8. You can now add and edit files withing the correct Folders.
9. When you want to start "Saving" changes you've made type "$ git stage ." to stage all files that you have made changes to.  You can also stage specific files as well if you want, but when in doubt, stage everything.
10. Now you can take a screen shot locally of the files you've staged by typing "$ git commit -m "Message"" where Message is a description of the changes you've made for the files you've staged.
11.  Finally, you can push changes from your local repository to the remote repository, but this is where we want to make sure we push to the right branch.
12. Type "$ git push" to push to the Develop branch.  You can now go on github and see your commits in the Develop branch.  Just remember that anything that belongs in Master must go through Develop first.
13. The next time you want to work, to make sure you are using the most up to date code, type "$ git pull" and your local repository will be updated to what is on the remote repository.  From now on you will only use pull and never clone like we did initially.
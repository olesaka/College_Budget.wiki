# Git Commands
### Instruction for setting up your local repository along with learning the basic git commands you'll be using

1. First, download and install Git on your computer
2. Open Git Bash and type "$ git config --global user.name "John Doe"" and use whatever name you want.
3. Then type "$ git config --global user.email johndoe@example.com" and use the email associated with your github account
4. Now that we have Git install and ready to go, Move into the directory where you want to manage the project on your computer.
5. Type "$ git clone "URL"" where the URL is the url to the repository.  This can be found by going to github, selecting "Clone or Download" and copying the given link that shows up.
6. This creates an entire copy of the remote repository on your computer and will be your local repository.
7. You can now add and edit files withing the correct Folders.
8. When you want to start "Saving" changes you've made type "$ git stage ." to stage all files that you have made changes to.  You can also stage specific files as well if you want, but when in doubt, stage everything.
9. Now you can take a screen shot locally of the files you've staged by typing "$ git commit -m "Message"" where Message is a description of the changes you've made for the files you've staged.
10.  Finally, you can push these changes from the local repository to the remote repository by typing "$ git push -u origin "Branch Name"" 
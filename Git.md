Adding an existing project to GitHub using the command line

Create a new repository on GitHub.

Open Terminal.

Change the current working directory to your local project.

Initialize the local directory as a Git repository.
	$ git init -b main

Add the files in your new local repository. This stages them for the first commit.
	$ git add .
	# Adds the files in the local repository and stages them for commit. To unstage a file, use 'git reset HEAD YOUR-FILE'.

Commit the files that you've staged in your local repository.
	$ git commit -m "First commit"
	# Commits the tracked changes and prepares them to be pushed to a remote repository. To remove this commit and modify the file, use 'git reset --soft HEAD~1' and commit and add the file again.

At the top of your GitHub repository's Quick Setup page and copy the remote repository URL.


In Terminal, add the URL for the remote repository where your local repository will be pushed.
	$ git branch -M main
	$ git remote add origin  <REMOTE_URL> 
	# Sets the new remote
	$ git remote -v
	# Verifies the new remote URL


Push the changes in your local repository to GitHub.
	$ git push -u origin main
	# Pushes the changes in your local repository up to the remote repository you specif


Push a new local branch to a remote Git repository and track it too

Create a new branch:
git checkout -b feature_branch_name
Edit, add and commit your files.
Push your branch to the remote repository:
git push -u origin feature_branch_name

Rebase Git Branch
First, checkout to your Branch3:

git checkout Branch3
Then merge the Branch1:

git merge Branch1
And if you want the updated commits of Branch1 on Branch2, you are probaly looking for git rebase

git checkout Branch2
git rebase Branch1


Renaming Git Branch
Follow the steps below to rename a Local and Remote Git Branch:

Start by switching to the local branch which you want to rename:

git checkout <old_name>
Rename the local branch by typing:

git branch -m <new_name>
At this point, you have renamed the local branch.

If you’ve already pushed the <old_name> branch to the remote repository , perform the next steps to rename the remote branch.

Push the <new_name> local branch and reset the upstream branch:

git push origin -u <new_name>
Delete the <old_name> remote branch:

git push origin --delete <old_name>
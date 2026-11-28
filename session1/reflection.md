Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance 

situation (for example finding when a bug appeared) and refer to your own commits. 



\-- Commit history is useful because it allows developers to track changes made to a project and identify when problems occur. For example, if a bug appears after updating a file, developers can check previous commits to find which change caused it. In my practical, I created several commits such as adding the README, updating my student details and creating the .gitignore file. This makes it easier to understand the changes made to the project over time.





Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise 

repository and scm-lab-evidence) as examples.



\-- Git is a version control tool used on my computer to track changes, create commits and manage branches. GitHub is an online platform where Git repositories can be stored and shared with others. In this practical, I used Git to manage my scm-lab-evidence repository locally, then uploaded it to GitHub. The GitHub Skills exercise was also hosted on GitHub, where I practised collaborating through branches and pull requests.





Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing 

main directly. What risk does this reduce? 



\-- Using a branch and pull request reduces the risk of introducing errors or unfinished changes directly into the main branch. Developers can work on their changes separately without affecting the main project. The pull request also allows changes to be reviewed before they are merged. This helps keep the main branch more stable and reliable.





Q4. State which of your commands changed only your computer and which changed GitHub. 



\-- Commands such as git init, git add, git commit, git status, git diff and git branch only affected my local computer. Commands such as git push uploaded my local commits to GitHub, while git pull downloaded and integrated changes from GitHub into my local repository. The git clone command copied a repository from GitHub to my computer without changing the original repository. Overall, git push was the main command I used to upload my work to GitHub.







\## Part 1: Git Concepts



Term \& Definition



Repository	-  A project folder that contains files and their Git history

Working tree	-  The current files and folders that can be viewed and modified

Staging area	-  An area where selected changes are prepared before committing

Commit		-  A saved snapshot of changes in the repository

Branch		-  A separate line of development

Merge		-  Combining changes from different branches 

Remote		-  A repository hosted in another location, such as GitHub

Push / Pull / Clone	-   Upload commits / Download and integrate commits / Copy a remote repository




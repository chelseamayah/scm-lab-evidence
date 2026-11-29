**Reflection**
Q1. Why is a commit history useful when maintaining software? Give one concrete maintenance situation (for example finding when a bug appeared) and refer to your own commits.



A commit history is useful because it records the changes made to a project over time. It helps developers understand what was changed and when the changes were made. For example, if a bug appears in the project, developers can check previous commits to identify which change might have caused the problem. In my practical, I created commits for the README file, .gitignore, and Session 1 notes, so I can refer to these commits to understand the changes I made.



Q2. Explain the difference between Git and GitHub, using your two repositories (the exercise repository and scm-lab-evidence) as examples.



Git is a version control tool installed on my computer that allows me to track changes, create commits, and manage branches. GitHub is an online platform that stores Git repositories and supports collaboration between developers. In this practical, I used Git to manage my local scm-lab-evidence repository and upload my work to GitHub. I also used GitHub for the GitHub Skills exercise repository, where I practised creating branches, commits, pull requests, and merging changes.



Q3. In the GitHub Skills exercise you worked on a branch and used a pull request instead of changing main directly. What risk does this reduce?



Using a separate branch and pull request reduces the risk of making incorrect changes directly to the main branch. It allows developers to work on new changes without affecting the main version of the project. Other team members can review the changes before they are merged. This helps identify mistakes early and reduces the possibility of introducing bugs into the main project.



Q4. State which of your commands changed only your computer and which changed GitHub.



Commands such as git init, git add, git commit, git branch, git switch, and git merge changed my local repository on my computer. The git clone command downloaded a copy of the repository from GitHub to my computer. The git push command uploaded my local commits to GitHub, while git pull downloaded and integrated changes from GitHub into my local repository. These commands helped me understand how local Git operations and online GitHub synchronisation work.




**Part 1 – Git Concepts**

|Term|Definition|
|-|-|
|Repository|A project folder that contains files and their complete Git history.|
|Working tree (working directory)|The files and folders that I can see and edit in my project.|
|Staging area (index)|An area where I select changes that I want to include in the next commit.|
|Commit|A saved snapshot of changes in the repository with a message, author, and date.|
|Branch|A separate line of development that allows work to be done without directly changing another branch.|
|Merge|The process of combining changes from two branches.|
|Remote|A version of a repository stored on another server, such as GitHub.|
|Push/Pull/Clone|Push uploads commits, pull downloads and integrates changes, and clone creates a local copy of a remote repository.|




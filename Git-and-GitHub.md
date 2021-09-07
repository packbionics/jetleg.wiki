For Git and GitHub practice, visit the [git-practice repository](https://github.com/packbionics/git-practice)

## What is Git?
In short, Git helps you keep track of changes in a project. 
 
Consider a team working on something together:
How can we make sure that everyone is basing their work on the latest files?  
If two persons modified the same file, how can we resolve conflicts in the content?

Git helps teams collaborate better by creating structures that organizes changes in the project.

![High-level example of Git usage](https://user-images.githubusercontent.com/59701038/132265182-91aef5e4-88c3-4a93-885c-2a683b98b88c.jpeg)

## What is GitHub?
Whenever you create a project using Git, a _repository_ is created. 
You can work on stuff in your Git repository locally, without an internet connection.  
However, you probably want to share your progress with collaborators at some point. 

This is where GitHub comes in. GitHub is a cloud-based service that hosts git repositories.  
So if you would like to update your team on your changes, you can upload the repository to GitHub.

Thus, Git is not the same as GitHub. While GitHub is the most popular platform for hosting Git repositories, there are a lot of alternative services such as GitBucket, GitLab, etc.

## Getting Started

### Installing Git

Please consult Google to install Git :)

### [SSH Keys Setup](https://github.com/packbionics/jetleg/wiki/1.-Setting-up-your-Development-Environment#gitgithub)

The development environment guide should contain instructions that help you setup SSH authentication.

## Cloning a Repository

### What is cloning?
Since GitHub hosts repositories online, the online repositories are “remote”.
If you have never worked on a certain project before, then the project’s repository is not on your computer.
To work on the repository, you must make a offline (local) copy of the online (remote) repository. This is known as “cloning”.

To try out cloning, clone the git-practice repository:

```git clone git@github.com:packbionics/git-practice.git```

When you do this, git will create a new folder called “git-practice” in your current folder:

```
current-folder
    |
    |-homework
    |-top-secret
    |-git-practice
          |
          |-stuff-inside-the-repository-1
          |-stuff-inside-the-repository-2
```

Now that you have a local copy of the repository, its time to make some changes!

### Ch-ch-ch-ch-changes
Changes can include things like adding a file, removing a file, or modifying a file’s contents.  
Try modifying ```test.txt``` in git-practice by adding your favorite food 🍰

Save the file, and in the terminal run  ```git status```

![](https://user-images.githubusercontent.com/59701038/132391146-92465ea2-6c6f-4a78-a32c-7d1284d0bc7e.png)

It should say something about untracked files. If you want to include your changes the next time you share your repository, you should run

```git add .```

Note: This will add all currently untracked files.

To create a snapshot of your local changes and update your local repository, run

```git commit -m “your message here”```

the `-m` flag and message that comes after helps you and your collaborators understand what changes were made.

When you make a commit, your local repository will add a node to the file history like so:


```
————(X)————(X)————-(X - New Node)
```

Each node will contain a snapshot of the repository’s state at the time of commit, thus keeping a history of changes.


### Pushing to remote

If it is just you working on a project (eg. a homework assignment), you can simply run
```git push origin main``` to upload your local repository to GitHub

This will update the remote repository’s state to your local repository’s state. 

However, this will not work for larger projects, since uncontrolled pushing to main can create messy, untested code

### Branching
[V useful tutorial 10/10 would recommend](https://learngitbranching.js.org/)
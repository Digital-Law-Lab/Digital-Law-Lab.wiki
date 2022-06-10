We don't use Docassemble's Playground to edit code.  This is because the Playground is too small and also doesn't work so well with Github.  Instead, we use Visual Studio Code and some custom python scripts to do our editing work and push our code to Docassemble for testing.

# Overview

* We code using Visual Studio Code
* All Github work is done on our PC.  We don't use Docassemble's GitHub integration
* The [Digital-Law-Lab](https://github.com/Digital-Law-Lab/Digital-Law-Lab) repository has the utility scripts we use for pushing code from VS Code to Docassemble

# Code Lifecycle

1. Clone GitHub repo to local PC
1. create a 'Project' in your Docassemble playground which will be used for running and testing
1. run `code .` in the cloned directory
1. Code away
1. Use our [`docassemble_playground_manager`](https://github.com/Digital-Law-Lab/Digital-Law-Lab/blob/main/docassemble_playground_manager.py) to push code from your PC to your Docassemble Project
1. test and run
1. Commit and push changes to GitHub occasionally for code reviews and for promotion to production
1. Go to step 3 and repeat!

# Setting up
### Install Stuff

* Install [Visual Studio Code](https://code.visualstudio.com/)
* Install [Git](https://git-scm.com/)
* We suggest you create a directory where you will store all your repositories.  eg: create a directory called `Software` in your home directory.  You can do this from the PowerShell command line:
```powershell
> cd $home
> mkdir Software
```
* Now it's time to clone your first repo.  We suggest you start with cloning [Digital Law Lab](https://github.com/Digital-Law-Lab/Digital-Law-Law)
  * Click on that link
  * Click on ![image](https://user-images.githubusercontent.com/582798/173044549-61253908-e629-4ffa-8143-e5d17923b5d2.png)and then click on the copy icon to copy the URL to the repo:
  * ![image](https://user-images.githubusercontent.com/582798/173044477-07d20edc-73d9-4f33-b47e-0b9a737b2478.png)
  * Now clone the repo into your new Software directory
  * ```
cd $home\Software
git clone https://github.com/Digital-Law-Lab/Digital-Law-Lab
```


### Setting up PowerShell
We're all coding on Windows 10.  We use PowerShell to help out with pushing code back and forwards.  So you'll need to allow the execution of PowerShell commands (which is not enabled by default).  You do this by setting the Execution Policy:

> `Set-ExecutionPolicy -ExecutionPolicy RermoteSigned -Scope CurrentUser`

You only need to do this once.

Next, you need to edit your PowerShell profile and add some `function()`s to help you with pushing your proo


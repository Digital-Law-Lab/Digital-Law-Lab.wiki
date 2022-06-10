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


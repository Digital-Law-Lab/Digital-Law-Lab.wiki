## Install stuff
* Install [Visual Studio Code](https://code.visualstudio.com/)
* Install [Git](https://git-scm.com/)

## Configure Stuff
### PowerShell
We suggest you create a directory where you will store all your repositories.  eg: create a directory called `Software` in your home directory.  You can do this from the PowerShell command line:
```powershell
> cd $home
> mkdir Software
```
### Clone the Digital Age repo
Now it's time to clone your first repo.  You should start with cloning [Digital Law Lab](https://github.com/Digital-Law-Lab/Digital-Law-Law).  That's where we keep the tools for the Code Lifcycle

* Click on this [Digital Law Lab](https://github.com/Digital-Law-Lab/Digital-Law-Law) link
* Click on ![image](https://user-images.githubusercontent.com/582798/173044549-61253908-e629-4ffa-8143-e5d17923b5d2.png)and then click on the copy icon to copy the URL to the repo:
  > ![image](https://user-images.githubusercontent.com/582798/173044477-07d20edc-73d9-4f33-b47e-0b9a737b2478.png)
* Now clone the repo into your new Software directory
  > (hint: you can type `git clone` and then press Ctrl-V to paste in the URL you just copied above)
  ```
  cd $home\Software
  git clone https://github.com/Digital-Law-Lab/Digital-Law-Lab
  ```
### Clone a Docassemble repo
All Docassemble repos start with `docassemble-`.  Find one of those and clone it to your `Software` directory using the instructions above.

### Set up a Docassemble Project
* In your Docassemble Playground, create a 'Project' for the repo you just cloned.  You need one project for every repo you clone.  
* A good idea is to match your Playground Project name with your cloned repo.  So, if your docassemble repo is called `docassemble-PackageName`, then you should call your Playground Project 'PackageName'.
1. Select 'Manage Projects' from here:
    > ![image](https://user-images.githubusercontent.com/582798/173049272-acff6cff-e884-432e-a4be-4efe6d510c41.png)
2. Select 'Add a new project'
1. Type in the name
1. Click on 'Save'

Now you have your first Project read to go!

### Setting up PowerShell for pushing code to Projects
We're all coding on Windows 10.  We use PowerShell to help out with pushing code back and forwards.  

#### Execution Policy
First, you need to allow the execution of PowerShell commands (which is not enabled by default).  You do this by setting the Execution Policy. Type this at a PowerShell prompt

> `Set-ExecutionPolicy -ExecutionPolicy RermoteSigned -Scope CurrentUser`

You only need to do this once.

#### Add an alias to your profile
Next, you need to edit your PowerShell profile and add some `function()`s to help you with pushing your code to Docassemble.  You'll need to add a function for every Docassemble repo you clone (There are smarter ways to do this but I'm too lazy to figure them out!)

Edit your PowerShell Profile
```powershell
> code $profile
```

Add this code:
```poweshell
$Software = "$home\Software"         # Assumes you created your Software directory in your home directory
$Secrets  = "$Software\secrets.json" # We assume you keep your API key in secrets.json in your Software directory
$MySecret = "dll_api_key"            # Change this to be whatever you called your API key when you set up your secrets.json
$DLL = "$Software\Digtal-Law-Lab" 
$PlaygroundManager = "$DLL\docassemble_playground_manager.py"

function pushPackageName {
  # This function will push the code in the docassemble-PackageName repo into the 
  # PackageName project in Docassemble.  We'll run this each time we want to run and/or
  # test the code.
  #
  # We need to create one of these functions for each docassemble package we work on. It's
  # a bit cumbersome but it's easy to understand.  When you copy this function for a new package
  # you will need to change:
  # - the name of the function (above)
  # - the value for $DAPackage (below)

  $DAPackage = "PackageName"
  $Repo = "$Software\docassemble-$DAPackage"
  py.exe $PlaygroundManager --secrets $Secrets --secret $MySecret --push --project $DAPackage --package $Repo
}
```
Save and exit. 

Now, you need to reload your profile.  Do this from the command line:
```
> . $profile
```
(yes, a full-stop, a space and then `$profile`.  That's how you reload your profile)
### Introduction
Use this procedure when 'copying' a repository of existing code from another repository into the Digital Law Lab so we can work on it.

### Clone and Mirror the Repository
Where we work on existing code (eg: code from LLAW3301 repo) we do not create a fork.  Instead we should mirror the repository into our Organisation.

Steps:

1. Create a new repository in Digital Law Lab using our [[Repository Naming Standard]] via the web browser
    > eg: we use the web browser to create a repo called `docassemble-CLCSA-00-service-directory`
2. Do a bare clone of the existing repository (command-line)
    > eg: we will clone from LLAW3301:  
    > `git clone --bare https://github.com/LLAW3301/docassemble-LLAW33012020S2P06.git`
3. Do a mirror push to the repo just created in step 1.
    > `git push --mirror https://github.com/Digital-Law-Lab/docassemble-CLCSA-00-service-directory`

### Clean out branches
If the repository mirrored is a LLAW3301 student project it will contain a number of branches that we no longer need.  Delete all branches except for `main`/`master`.

### Create working branch structure
1. Create a `next` branch from `main`/`master`
1. Create `next_AAAA` branches for each team member from `next`
    > where `AAAA` is the GitHub username of each team member

### Create Slack channel
On [our Slack](https://digital-law-lab.slack.com) create a new channel for this repository.

Channel naming convention:

1. Use the same name as the repo but omit the `docassemble-` portion for docassemble packages
    > eg: the channel for the `docassemble-CLCSA-01-serivce-directory` is called `clcsa-01-service-directory`
2. Note the Slack requires channel names to be in lower case.
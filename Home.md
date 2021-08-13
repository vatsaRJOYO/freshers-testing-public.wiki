Welcome to the freshers-testing-public wiki!


# Github setup and usage  

Initial github setup and usage.
OYO and Github recommends to use 2-Factor Authentication.

All OYO repositories are private and you would have access only when you are added in any of OYO's Github Team.  Contact your mentor / Manager for exact instructions.

## First time Git setup in local machine  

Remember:  The steps of this section must be done once for every new machine that you will like to have access to your Github account.

### Generate new ssh key  

In the example, I am assuming your key's name to be `oyo_git` .  This means your public key would be `oyo_git.pub` and private key (**DO NOT SHARE**) would be `oyo_git`.  You can store your keys anywhere on the local machine, though it is usually stored in `/Users/you/.ssh` directory (`you` is your user account name on your Mac OS pc ).  

Do not Add key to ssh agent right away. Follow the instructions from [here](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#generating-a-new-ssh-key).  Do not proceed to the [Adding your SSH key to the ssh-agent
](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent)  section just yet.

### Adding SSH keys to GitHub account

You just created a lock and key.  The `.pub` file is the lock (aka. Public Key) that everyone can see and hence, public and the other file generated is the key (private key) that only you should have.  But for your lock to function,  it must hand from a door - your Github account.

Remember:  NEVER copy the contents or share the contents of the private key.

Time to hang your lock.  Follow the instructions from [here](https://docs.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account).  

### Adding your SSH key to the ssh-agent Permanantly (choice - 1)

The instruction [here](https://docs.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent#adding-your-ssh-key-to-the-ssh-agent)  adds your ssh key to a keyring permanantly.  This means you wouldn't have to add the keys everytime. It will ask for a password on startup and that's it. I do not do this as adding multiple keys usually slows down the pull push and other remote commands.  I just add the keys to the agent when I need them.  More on that in the later section.  

### (Optional) Setting global user credentials

Setting up user credentials is useful so that when you push your changes, GitHub and everyone else would know who did it.  

**Global** credentials means that you would use the same credentials / GitHub account for all repos in a machine.  It is not advised to do this if you work on a shared computer or like me, you work on other GitHub accounts apart from the one OYO provides you on the same computer.  In the latter, I set the configurations for each repo.  

## Cloning a repo

Your repository can be a local repository on your pc or a remore repositry, hosted on GitHub.  The process of *cloning* is when you take a remote repository and make a copy of it locally, with a link (called `origin`) to the original remore repository.  
Now that you added the lock to the GitHub account, you would have to use the key to perform any operation (clone, push, pull, fetch) pertaining to your remote (i.e. on GitHub repository).  

### Adding your SSH key to the ssh-agent temporarily (choice-2)

If you did **not** perfrom the **Adding your SSH key to the ssh-agent Permanantly (choice - 1)** section before,  you need to perfrom this action for every session you need access to remote repository.

```(bash)
eval "$(ssh-agent -s)"
# expected output:  > Agent pid 59566

ssh-add <path-to-keys-directory>/<key-name>
# example:  ssh-add ~/.ssh/id_rsa
# you might have to enter the password
# expected output after password:  Identity added: <path-to-keys-directory>/<key-name>

```

### Git Clone  

Within the main page of your repository, look for the green "Code &#8595; "  button and click it to reveal a dropdown window. Click on **SSH**, copy the url in the dialog.  

`git clone <the-copied-url>`  
example: `git@github.com:vatsaRJOYO/myRefs.git`  

### Commonly used Git commands

1. add:  `git add <all-the-files>`
1. commit: `git commit -s -m "<the-commit-message>"`
1. pull from remote:`origin`'s `<remote-branch>` into the current branch: `git pull origin <remote-branch>`  
1. push current branch to remote:`origin`'s `<remote-branch>` :  `git push origin <remote-branch>`  
1. create a new branch from current branch:  <https://stackoverflow.com/a/4470822>  
1. create new branch in the same state as old branch: <https://stackoverflow.com/a/14998980>  
1. push a new local branch to non-existant remote branch: <https://www.git-tower.com/learn/git/commands/git-push>  
1. to remove files from unpushed commit: <https://devconnected.com/how-to-remove-files-from-git-commit/>  

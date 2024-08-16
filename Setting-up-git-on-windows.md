As the robot controller uses windows, which high energy physicists may be a little rusty on, here is a quick guide to setting up git so the robot code can be directly pushed to the repo.

First install git, there are a couple of ways to do this but the most straightforward is to [download the standalone installer from the git website](https://git-scm.com/download/win) and then click through for the default settings (or make changes if you see appropriate for your site).

There are a couple of minor differences between setting up your [ssh key for windows](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent?platform=windows) related to how ssh-agent works.
You will need to make sure the `OpenSS Authentication Agent` is running, you can check this by going to the start menu/search function and going to Services. By default this is disabled, and you may need to ask your administrator to set the startup type to "Manual" or "Automatic" - Manual should be fine as you can initiate it in the command line when it is called. So if you don't have admin rights, get them to change the startup type and then use either 
```
Start-Service ssh-agent
```
or 
```
$command="ssh-agent -s"
Invoke-Expression $command
```
which is the powershell version of the `eval` command

Once this is done, the process of adding your public key to your github page is as usual.
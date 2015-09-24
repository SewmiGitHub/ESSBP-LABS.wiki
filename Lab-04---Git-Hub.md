# HCI Design

## Source Control

1.Download the setup files available at htt://d.ucsd.edu/class/into-hci/2015/vagrant.zip

2.Unzip the folder and rename it to ‘introHCI’ inside Documents.

![](https://github.com/SewmiGitHub/Images/blob/master/HCI/1.JPG)

3.Go to https://github.com/IntroHCI/lab1 and Fork the lab, this will clone the repository in to the GitHub account.

4.Copy the clone URL. That is,https://github.com/SewmiGitHub/lab1.git. This is because we need to push the change to the Github later on, and it is not possible if we clone the original repo, since we are not the owner of the original repo.

5.In the Pc, Go to ‘Start Menu’ – ‘Git’ – ‘Git Bash’, and change the present working directory to /Documents/intro HCI.

6.Using git clone, clone the repo inside of introHCI, usind the following command: git clone https://github.com/SewmiGitHub/lab1.git.

7.Open the file Documents\introHCI\lab1\static\index.html using the Sublime Editor, and add your information.

8.Browse index.html using the files on the hard drive.

9.After adding more content to the portfolio, push it to GitHub using the following commands:

gitconfig --global user.name "Sewmi Rajapaksha"
gitconfig --global user.email "it12101566@my.sliit.lk"
gitconfig --global push.default simple

10.Usage of the commands ‘git status’ and ‘git add’.

git status – git tells you which foles would get committed.
Make sure that you're in the lab1 directory --- this command only works within a directory that is a git repository.

git add filename – Tells git that a file should be included in the commit.


11.Usage of the commands ‘git commit’, ‘git pull’ and ‘git push’.

git commit –m “Commit message” – Performs a local commit. It is not pushed to the server. Do this often – it’s a save point.


git pull – Merges in any new commits from the server.

git push – Shares all local commits back with the git server.


12.GitHub reflects the commit.

## Preparing the Server

13.Install the‘vbguest’ plugin for VirtualBox guest tools.

Use the following command to install: vagrant plugin install vagrant-vbguest

14.Run vagrant up in the introHCI directory.




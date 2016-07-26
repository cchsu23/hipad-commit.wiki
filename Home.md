# Prerequisite:

1. $sudo apt-get install dialog wget dos2unix
2. $git clone https://github.com/cchsu23/hipad-commit.git ~/.hipad-commit
3. $git config --global core.editor "~/.hipad-commit/hipad-commit.sh && nano"

Now , test 

`

a. $git commit
      
b. $git commit --amend
`

PS: 
If you get error message as below to install dos2unix, 
you can apply the command "sudo apt-get install git" and try to install dos2unix again.

Reading package lists... Done
Building dependency tree       
Reading state information... Done
You might want to run 'apt-get -f install' to correct these:
The following packages have unmet dependencies:
 git : Depends: git-man (< 1:1.7.9.5-.) but 1:1.9.1-1 is to be installed
 git-gui : Depends: git (> 1:1.9.1)
 git-svn : Depends: git (> 1:1.9.1)
           Breaks: git (< 1:1.8.3~rc1-1.)
 gitk : Depends: git (> 1:1.9.1)
E: Unmet dependencies. Try 'apt-get -f install' with no packages (or specify a solution).


# .gittemplate   This is original version

[Project][Customer][Category][Feature][BugID] Summary

Why:
How:
Verify steps: N/A
Possible effects:


# Configuration 

feature list: https://goo.gl/TqL3Qt

Add project to project.list for 1st field

Add customer to customer.list for 2nd field

Add category to category.list for 3rd field

Add feature to feature.list for 4th field

Input BugId #xxxxxx for 5th field

........ 

# Update Hipad Commit Project

`
cd ~/.hipad-commit && git pull
`



#Hipad Git Log
#Prerequisite:
`
git config --global alias.hipad-git-log '!~/.hipad-commit/hipad-git-log.sh'
`
Now , test 

`
git hipad-git-log
`

#UI
![Hipad Git Log](https://drive.google.com/file/d/0B5nSg8T3-ih1VlNFaXhVNHlOLTg/view?usp=sharing)
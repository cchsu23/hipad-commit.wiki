# Prerequisite:

1. $sudo apt-get install dialog wget dos2unix gnumeric
2. $git clone https://github.com/cchsu23/hipad-commit.git ~/.hipad-commit
3. git config --global core.editor "~/.hipad-commit/hipad-commit.sh && nano"
or VIM
3. git config --global core.editor "~/.hipad-commit/hipad-commit.sh && vim"

Now , test 
`$git commit`            `$git commit --amend`

# Restore git commit setting:
1. $git config --global core.editor nano
2. $git config --global commit.template ~/gittemplate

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


#. Update Hipad Commit Project
cd ~/.hipad-commit && git pull


# .gittemplate   This is original version

BugID [以後多的bugid，用 "-"  號 minus串聯]  ,  Summary  (以後別出現 "["   " ]"    ","   這三個關鍵字 )

[Project][Customer][Category][Feature][BugID] Summary

Why:

How:

Verify steps: N/A

Possible effects:

# Configuration 

feature list: google "link":https://goo.gl/TqL3Qt

yiqixie "link":https://yiqixie.com/s/home/fcAB2o1EdPAWp8YnYvqTcfECp

每次更新過feature list後，請務必在 sync google/yiqixie 的dialog 選擇 YES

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
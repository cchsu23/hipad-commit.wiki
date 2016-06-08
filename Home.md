# Prerequisite:

1. sudo apt-get install dialog

2. git clone https://github.com/cchsu23/hipad-commit.git ~/.hipad-commit


3. git config --global core.editor "~/.hipad-commit/hipad-commit.sh && nano"


Now , test 
`
a. $git commit       
b. $git commit --amend
`


# .gittemplate   This is original version

[Project][Branch][Component][BugID(optional)] Summary

Why:

How:

Verify steps: N/A

Possible effects:




# Configuration feature list: https://goo.gl/TqL3Qt

Add project to project.list for 1st field

Add team to team.list for 2nd field

Add customer to customer.list for 3rd field

Add feature to feature/$team/$customer.list for 4th field

Input BugId #xxxxxx for 5th field

........ 
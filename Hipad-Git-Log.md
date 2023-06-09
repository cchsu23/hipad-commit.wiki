#Prerequisite:
`
$git config --global alias.hipad-git-log '!~/.hipad-commit/hipad-git-log.sh'
`

Now , test 

`
git hipad-git-log
`

#UI
![Hipad Git Log](https://github.com/cchsu23/image/blob/master/hipad_gitlog.PNG)

#Result
Will be here ~/.hipad-commit/output/final.csv



#Get Patches from gerrit server
`
ssh -p 29418 gerrit.jet-opto.com.tw gerrit query --format=JSON status:merged project:pana_dvr_main branch:GEN5AM_905 > 1.json
`
#![json to excel](https://www.convertcsv.com/json-to-csv.htm)



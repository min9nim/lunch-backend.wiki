### 서비스주소
https://lunch-219215.appspot.com


### 앱배포
```
$ ~/deploy-lunch.sh
```

deploy-lunch.sh 내용
```
#!/bin/sh
cd /home/min9nim/src/lunch-backend
git stash
str=`git pull`
if [ "$str" != "Already up-to-date." ];then
    cp ../dbConfig.js .
    gcloud config set project lunch-219215
    gcloud app deploy --quiet
else
    echo "AppDeploy is not required caz it's up-tp-date"
fi
git stash drop
```
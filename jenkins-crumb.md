```
JENKINS_URL="http://jenkins.xx.com"
USER="username"
PASSWORD="************"
crumb=$(curl -s -X GET http://${JENKINS_URL}/crumbIssuer/api/json --user "${USER}:${PASSWORD}"| python -c 'import json,sys;obj=json.load(sys.stdin);print obj["crumb"];' )

echo $crumb
curl -X POST  http://${JENKINS_URL}/job/A1.DEPLOY/build --user "${USER}:${PASSWORD}" --header "Jenkins-Crumb:${crumb}"
```
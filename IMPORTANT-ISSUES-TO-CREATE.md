Welcome to the ProjectReact wiki!

* install dependencies use this command
**npm install**
* run application web on cliente side
**npm run dev**
* import json file to mongocloud
- **go to admin mongo**
- **on section Data import and Export tool, copy'mongo import' option**
- **paste before line copied on new terminal include npx**
- **change tags DATABASE, NAME COLLECTION, FILETYPE AND FILENAME (PATH FILE NAME, WILL BE ON PROYECT FOLFER)**

mongoimport --host AppsCluster-shard-0/appscluster-shard-00-00-ux9qy.mongodb.net:27017,appscluster-shard-00-01-ux9qy.mongodb.net:27017,appscluster-shard-00-02-ux9qy.mongodb.net:27017 --ssl --username user --password <PASSWORD> --authenticationDatabase admin --db <DATABASE> --collection <COLLECTION> --type <FILETYPE> --file <FILENAME>

* run app server side
** on another tab terminal with **node server**
* Install express-generator && nodemon
```
/> npm -g express-generator nodemon
```
* go to workspace folder on Command Prompt
```
/> cd workspace
```
* git clone
```
workspace/> git clone [https://github.com/yourname/nodejs-blog.git]
```
* go to your project folder
```
workspace/> cd nodejs-blog
```
* generate express project 
```
nodejs-blog/> express --view=ejs
  destination is not empty, continue? [y/N] --> Y
```
* install modules
```
nodejs-blog/> npm i # or yarn
```
* run Atom & add project folder
* run project
```
nodejs-blog/> npm start
```
* open web browser and visit
http://localhost:3000
* add 'dev' script in package.json
```javascript
  "scripts": {
    "start": "node ./bin/www",
    "dev": "nodemon -e .ejs,.js,.css ./bin/www" // <- here
  },
```

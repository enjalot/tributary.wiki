Tributary is an experimental environment and an experimental project. We are playing with
different "views" on code which have different assumptions. Once you get into it you may
find you want to make your own view. 

#Setup
Make sure you have a recent Python, 2.6+ should work.  
Install flask:  
```
sudo easy_install flask
```
or 
```
sudo pip install flask
```

```
git clone https://github.com/enjalot/tributary
cd ./tributary
python ./app.py
```
Open your browser to http://localhost:8888/ or http://localhost:8888/tributary

#Github Auth
If you want to have github authentication working you will need to setup a github app:
https://github.com/settings/applications/new
```
Application Name: foo
Main URL, Callback URL = http://localhost:8888/github-authenticated
```

Then fill out the local_settings.py (see local_settings_example.py)


#Submodules:
A couple of external (client side) libraries are included as submodules, to use them:
```
git submodule init
git submodule update
```
These modules are:  
**d3-plugins** mostly for the cie plugin for color spaces.  
https://github.com/d3/d3-plugins  
found in: static/lib/d3plugins

**Visualization-Data** Some useful and commonly used data (like US state and World country boundaries) are provided by Zack Maril's repo  
https://github.com/zmaril/Visualization-Data  
found in: static/data  


#Apache
If you want to deploy behind apache, check out the sample apache config in server/sample_apache_config.txt  
Make sure you have mod_wsgi enabled!

#node_modules and server.js
server.js is still under active development as a replacement for the python/flask based server.  These node.js modules are needed to `make` and run `node server.js` 
* uglify-js@1
* handlebars
* less
* express
* connect-mongo
* mongoskin

server.js also requires settings.js with the following defined:
```
var config = {
    port: 8080,
    SECRET: "SECRET",
    GITHUB_CLIENT_ID: "id",
    GITHUB_CLIENT_SECRET: "gitsecret",
    IMGUR_CLIENT_ID: "id",
};
module.exports = config;
```
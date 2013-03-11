The tributary plugin system allows you to customize the tributary environment to enable new functionality.
Tributary's core functionality is being rewritten as plugins to make it easier to improve.

A current restriction is that plugins need to be served from a CORS enabled host.

# Using a plugin
You can load a plugin by giving tributary a url to your __plugin.json__ file:
```js
var tb = Tributary();  
tb.loadPlugin(
  "/static/plugins/play/plugin.json",  
  options,  //Object: options to pass to the plugin if any  
  function(err) { 
    //error callback 
  });  
```

# Official plugins
* [Play](https://github.com/enjalot/tributary/wiki/Plugins:-Play)  
  This provides a run loop, including some special features for playing with time.  
* [Simple](https://github.com/enjalot/tributary/wiki/Plugins:-Simple)  
  This is a demonstration plugin which is easy to start with. It only adds some text to the screen and changes on variable on the tributary object  

# Developing a plugin
Plugins are currently expected to provide the following files:  
* __plugin.json__  
* __index.js__  
* __index.html__  
* __style.css__  

The __index.html__ and __style.css__ may be empty.  
__index.js__ must be of the form:
```js
Tributary.plugin("myPluginId", myPluginFunction);

function myPluginFunction(tributary, plugin) {
  plugin.activate = function() {}; //initialize, add things to the page
  plugin.deactivate = function() {}; //remove things from the tributary object or page as needed
  //you have access to plugin.options which includes
  //plugins.options.elId (a unique id for a div created for the plugin)
  return plugin;
}
```

Your __plugin.json__ is a manifest like:
```js
{
  "id": "play"
, "description": "time controls, play with time!"
, "url": "/static/plugins/play"
, "js": "index.js"
, "html": "index.html"
, "css": "style.css"
}
```

The __js__, __html__, and __css__ objects are optional, so you can create a plugin that is just __js__ or just __css__ and __html__, depending on what you want your plugin to do. 

The plugin architecture code can be found:  
[here](https://github.com/enjalot/tributary/blob/master/src/plugin.js)

Default plugins are loaded by tributary:
[here](https://github.com/enjalot/tributary/blob/master/sandbox/templates/inlet.handlebars#L198)
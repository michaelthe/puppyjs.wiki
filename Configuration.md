### The Puppy configuration options

You can fine-tune Puppy by passing arguments to `puppy serve` and `puppy test`. Below you can find all the options. Beware which arguments cannot be passed in command line.

Example: 

```javascript
puppy serve --port 9090
```

* **port**  
    
    This sets the port for all servers (Websocket, API, Static files)

* **ws** 

    is the flag for setting a custom file for the web socket definition file, Puppy needs it to be at the top level of the current directory next to package.json 
    
* **ws-port** 

    is the flag for setting a custom port for connecting using web socket.  Default port is **8080**
    
* **ws-url** 

    is the flag for setting a custom url for connecting using web socket. Default url is **/ws** 

* **api**

    is the flag for setting a custom file for the HTTP API definition file. **Note** this file needs to be at the top level of the current working directory next to the package.json file. Default file that Puppy will search for use **puppy.api.js**.
    
* **api-port** 
    
    is the flag for setting a custom port for connecting using HTTP.  Default port is **8080**
    
* **verbose**

    You can set this option to `true` if you want to have more specific logs spat out by Puppy. Default value is **false**.
    
* **headless**

    You can set this option to `true` if you want avoid showing a browser window when running end-to-end tests. Default **false**
    
* **inspect**

    You can set this option to `true` if you want to be able to use a debugger in Puppy's source code. Default **false**
    
* **static-dir**
    
   Define your own static dir in the current working directory for serving static assets. Default **dist**
   
* **index-file**
    
   Define your own index.html as an entrypoint in the current working directory. Default **index.html**

* **ext-prefix**#### Using command-line arguments
    
   Define the extension prefix for the test suites you wish to run. Default **pup**

   For example: `puppy test --ext-prefix e2e`


* **devtools**
    
   Whether devtools should be open when running tests. Default **true**

* **window-width (config file only)**
    
   Defines the window width when running tests. Default **1920**

* **window-height (config file only)**   
 
   Defines the window height when running tests. Default **1080**

* **viewport-width (config file only)**
    
   Defines the viewport width when running tests. This is the width inside the browser page. Beware that if devtools are enabled, you need to compensate for the width lost. From our tests the devtools default width is about 580px. Default **1920**

* **viewport-height (config file only)**
    
   Defines the window height when running tests. This is the height inside the browser page. Default **1080**

#### Using Puppy config file `puppy.config.js`

Please note that the options below are in **camelCase** whereas above are defined in **kebab-case**.
In the config file snapshot below, what you see there are the `default` values. 

```javascript
const path = require('path')

module.exports = {
    ws: path.resolve(process.cwd(), 'puppy.ws.js'),
    api: path.resolve(process.cwd(), 'puppy.api.js'),
    
    port: 8080,
    wsPort: 8080,
    apiPort: 8080,
    
    verbose: false,
    headless: false,
    
    wsUrl: '/ws',
    indexFile: 'index.html',
    staticDir: path.resolve(process.cwd(), 'dist')

    extPrefix: 'pup',

    devtools: true,
    windowWidth: 1920,
    windowHeight: 1080,
    viewportWidth: 1300,
    viewportHeight: 1080
}

```
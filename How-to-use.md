### How to use 

There are two ways that you can use Puppy. For development purposes and for end-to-end testing using Jest and Puppeteer.

For `development` you can use the following command:

`puppy serve`

For `testing` you can use the following command:

`puppy test`

When Puppy is used in development mode, it automatically watches for changes made to `puppy.ws.js` and `puppy.api.js` files and reloads them. 

**Note** Changes made to `puppy.ws.js` need a page reload in the browser to take effect while changes to `puppy.api.js` are instant.

When using `puppy serve` you can observe the current values used for the ports, static dir etc as seen below

```javascript
Puppy is listening on port 65000!
Puppy static is listening on port 8080!
Puppy static dir is: <current project DIR>/dist!
Puppy static index file: index.html!
Puppy static api is listening on port 8080!
Puppy ws is listening on port 8080!
Puppy ws URL is set to /ws!

```
# Project Structure
* [/](#root)
  * [app.js](#app.js)
  * [chrome_extension](#chromeextension)
    * [content.js](#chrome_extensioncontent.js)
  * [public](#public)
    * [images](#publicimages)
    * [scripts](#publicscripts)
      * [chat.js](#publicscriptschat.js)
      * [chatroom.js](#publicscriptschatroom.js)
      * [googleAuthentication.js](#publicscriptsgoogleAuthentication.js)
    * [stylesheets](#stylesheets)
      *  [login.css](#stylesheetslogin.css)
      *  [style.css](#stylesheetsstyle.css)
  * [routes](#routes)
    * [routes.js](#routes.js)
    * [chat.js](#chat.js)
  * [views](#views)
  * [index.html](#viewsindex.html)
  * [login.html](#viewslogin.html)    

---

## /
### app.js

```js
//[Deprecated] - sets the the dependencies being used 
app.configure(function(){...})
```
```js
//[Deprecated] - determines how express handles errors in production and development mode
app.configure('{development | production}', function()...) 
```
```js
//[Deprecated] - redirects user to 'views/index.html' when accessing the root. The use of sendFile() needs to be updated. 
app.get('/', function(req, res) {
    params = req.params.id;
	res.sendfile('views/index.html', {root:__dirname});
    });
```
```js
//[Deprecated] - redirects user to 'views/login.html'. The use of sendFile() needs to be updated. 
app.get('/login', function(req, res) {
        params = req.params.id;
        res.sendfile('views/login.html', {root:__dirname});
    });
```
```js
//[Deprecated] - parses the parameter following 'root/' and uses it as a page id. "views/chatroom.html" is then loaded. The use of sendFile() needs to be updated. 
app.get('/:id', function(req, res) {
    params = req.params.id;
	res.sendfile('views/chatroom.html', {root:__dirname});
    });
```
```js
// development mode uses `localhost:3000` | production mode uses the environment variable port
io = io.listen(app);
var port = process.env.PORT || 3000;
```js
//decodes url characters by replacing ASCII characters
function htmlEntities(str) {...}
```
```js
//activates the socket listener
//stores valid username in socket session  
io.sockets.on('connection', function(socket){..}
```
```js
//adds the new user to the chatroom user list
io.sockets.in(socket.room).emit("updateUsers", {usernames:localUser[""+params]})
```
```
//appends new message after clicking the "Send" button.
socket.on('message', function(msg) {...}
```
```js
//removes the user from the chatroom/ user list once they leave a chatroom
socket.on('disconnect', function() {...}
```

### /package.json

See [https://docs.npmjs.com/files/package.json](https://docs.npmjs.com/files/package.json) for more info.

## /chrome_extension
###/chrome_extension/content.js
```js
//listener is fired on run time to check if the add on icon has been clicked. 
//on click the "getURL" function parses the URL and prints it to the developer console.
chrome.runtime.onMessage.addListener(
    function getUrl (request, sender, sendResponse) { ... } )
```

## /public

### public/images

### public/scripts
### public/scripts/chat.js
### public/scripts/chatroom.js
### public/scripts/googleAuthentication.js

### public/stylesheets
### public/stylesheets/login.css
### public/stylesheets/style.css

## /routes
### routes/index.js

## /views
### views/chatroom.html
### views/index.html
### views/login.html

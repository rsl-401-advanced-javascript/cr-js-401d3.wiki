In this tutorial we will walk through the necessary steps to create a simple node server using the Express Node module.

First step is to create the project folder with `mkdir myApp`, and change into said folder with `cd myApp`.

The next step is to create the file from which our application will be served: `echo > server.js`.

We now need to create our Node project and install Express: `npm init -y ; npm install --save-dev express`.

Now that we have our dependencies installed we can create our server. The first step is to import Express into our `server.js` file: <pre>const express = require('express');</pre>
Next, we need to create an instance of Express: <pre>const app = express();</pre>
Finally, we need to start our server on port 3000: <pre>app.listen(3000, () => console.log('App listening on port 3000');</pre>

Our app is finally ready to start running. In the terminal run `node server.js` and you voila!
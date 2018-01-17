```
package.json
{
  ......
  "main": "app.js",
  ......
}
```
First create a directory named `myapp`, change to it and run `npm init`. Then install `express` as a dependency.

In the `myapp` directory, create a file named `app.js` and copy in the code from the example above.
```
$ touch app.js
```
```
const express = require('express')
const app = express()

app.get('/', (req, res) => res.send('Hello World!'))

app.listen(3000, () => console.log('Example app listening on port 3000!'))
```

Run the app with the following command:
```
$ node app.js
Example app listening on port 3000!
```

Then, load `http://localhost:3000/` in a browser to see the output.
Using the Doubler to serve scripts (and other code) used in a browser is a way to isolate your testing from the external dependency.

## Define Endpoint

Add a section to your Doubler config file something like this:

```json
{
   "request": {
      "method": "GET",
      "url": "/etc/the_script.js"
   },
   "response": {
      "fixture": "theScriptFixture.js"
   }
},
```

## Create Fixture

Create a fixture file in you fixture folder (wherever you have fixtures configured to be stored)

**theScriptFixture.js**

```javascript
const theScriptText = `
	window.DoSomethingUseful = function () {
            return 42;
        }
	console.log("Doubled Script Loaded")
`

module.exports = theScriptText
```


## Use in `<script>` Tag

Use it straight from the Doubler:

```html

<script src="http://localhost:3000/etc/the_script.js"></script>

```

Or use some form of configuration management. You might be using WebPack and the htmlWebpackPlugin to define values that can be used:

```html

<script src="<%= htmlWebpackPlugin.options.theScriptText %>"></script>

```


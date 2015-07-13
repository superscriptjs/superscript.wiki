## Making a custom function (or object) available from within a plugin

For this you just need to pass it into the bot options, when creating the new superscript bot object.

Here is an example:

```
var superscript = require("superscript");

var options = {};
options['factSystem'] = factSystem;
options['mongoose'] = mongoose;
options['scope'] = {
  'customFunction': function(a, b) { return a + b }
}

new superscript(options, function(err, bot) {
   // bot stuff, request, reply
});
```

the keyname to use is **'scope'** key, this will mixin to the plugins.
Then from your custom plugin you have the function available. i.e..: **this.customFunction()**

This is useful, if you want some resource to be available in all the plugins and want to get it initialized at the start of the bot server. Another way to make some resource available in all the plugins is to declare and initialize it in one of the plugins and export it as a module, which can be **require()**'ed by other plugins by referencing to that plugin file. But that will introduce dependencies among plugins, which will be hard to document and they loose their modularity.

Here is the line that calls the plugin.
https://github.com/silentrob/superscript/blob/master/lib/processtags.js#L51-L52
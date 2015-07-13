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
Then from your custom plugin you have the function available. i.e..: this.customFunction()

Here is the line that calls the plugin.
https://github.com/silentrob/superscript/blob/master/lib/processtags.js#L51-L52
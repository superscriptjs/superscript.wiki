

# Replies
We have seen examples of replies in some of the above examples. Replies appear exactly as they are written–grammar, mistakes and all.

### Basic replies
```
+ Hello *
- Hi, good to see you!
```
If you write more replies, the system will choose a random one, deliver it to the user and then discard it, so it is never used again. If the user asks the same question again, he will be delivered one of the remaining answers and that answer is discarded, too, and the process repeats until there are no more answers. So it is a good idea to have a few replies for every trigger. This will also keep your dialogue less robotic and more natural.
```
+ Hello *
- Hi, good to see you!
- Hey, welcome back!
- Hello to you too!
```
If we don’t want an answer to be discarded from a set of replies, we can add **{keep}** in front of it. This is especially useful in conversations, or to make sure the user gets a reply anytime.
```
+ Hello *
- {keep} Hi, good to see you!
- Hey, welcome back!
- Hello to you too!
```
Longer replies can be split on more lines manually, in the SuperScript editor reply text area (or by using \n in SuperScript):
```
+ Hello *
- Hi, good to see you!
- How are you today?
```
You can use alternates in replies, same as in inputs:
```
- Hi, (good|great) to see you!
```
will reply with **Hi, good to see you!** or **Hi, great to see you!**. This allows you to be more diverse in replies, without writing separate replies.


## Capturing data back
Sometimes you want to return the result of what was said back to the user in the reply. This is easily done by using the `<cap>` tag in replies.
```
+ my name is *2
- Nice to meet you, <cap>!
```

In the above example, the input **My name is John Doe** will trigger a reply **Nice to meet you, John Doe!**

If you have more than one thing you want to capture, just add a number to the `<cap>`:
```
+ *1 is taller than *2
- Are you sure that <cap1> is taller than <cap2>?
```
* Generic wildcards and optionals are not captured.
* Variable length, precise length, min-max wildcards, alternates, wordnet keywords and parts of speech are captured.

## Redirecting `{@__reply__}``
Sometimes you want to reuse the same reply/set of replies in more than one gambit. Instead of duplicating, you can define this set of replies in a new gambit, then redirect to it (we use double underscore to delimit it rather to avoid confusing it with regular gambits, it’s not a technical requirement):
```
+ hello my friend
- {@__greeting__} How are you today?
+ __greeting__
- Hi there!
- Hello to you too!
- Howdy!
```

will match **Hello my friend!** and reply with one of these three replies:
* **Hi there! How are you today?**
* **Hello to you too! How are you today?**
* **Howdy! How are you today?**

Unlike regular replies, these are truly random (not a random sequence), meaning you can get the same reply even three times in a row. When using a redirect, it should be a NxM random combination, providing each N has a redirect to M.


## Custom functions (Plugins)

This is where things get interesting. Replies can execute a custom function where they have access to the entire message object, the user object and other resources like the fact databases. You can also pass parameters to the functions from captured input parts.
```
+ * weather in <name>?
- ^getWeather(<cap1>)
```

Functions are imported from the plugin folder at load time and are async Node.js functions.
```
exports.getWeather = function(city, cb) {
  cb(null, "It is probably sunny in " + city);
}
```

You can have more than one function in a reply, so this is also valid:
```
+ It is ^callFunction1() and ^callFunction2()
```

The results of the callback will replace the function name. You can even nest functions within callback replies, so this is valid too.
```
+ ^nestedAFunction()
```

```
exports.nestedAFunction = function(cb) {
  cb(null, "We ^nestedBFunction()");
}
exports.nestedBFunction = function(cb) {
  cb(null, "are done");
}
```

The final reply will be **We are done**. The above example is contrived, remember you can also require the module and call the function directly from within the plugin code. This is also true for other NPM modules.

### what is “this”
Custom functions are called in their own scope. This is done to give you control over most of the important bits of the system.
``` 
this.message
```

We expose the entire message object which is broken down 12 different ways and includes all the words in raw and lemma form, all the parts-of-speech and even compound 'things' like entities and dates.
``` 
this.user
```

The user who sent the message as we know them. This will allow us to see the past messages in their history, how many conversation replies we have had, and when the conversation started.

We also have direct access to the user’s memory.

```
this.user.memory
this.user.memory.db
```

Also, the entire message and reply history from the user (an array of past utterances and replies can accessed using
```
this.user.__history__
```

From the user memory you can query a sub-level graph DB for known facts the user may have shared or save new ones.
``` 
this.botfacts
this.botfacts.db 
```

This is identical to the sub-level graph for the user except it contains only things about the bot and can be loaded on init.
``` 
this.facts
this.facts.db
```

This is similar to the users sub-level graph except it contains all the global facts.
``` 
this.topicSystem
```

We expose the topic system to the plugins in case you want to create a new topic reply or trigger dynamically.

Because you are in the fun wild world of Node.js you can also install any library from NPM and use it, and since the plugs are async, you can even make calls to Databases, API's or other remote web services.

There will be an entire doc on custom functions, but for now, explore this inside the plugins and review the test suite to get a better picture of some of the things possible.


### Function examples
These functions are shipped with SuperScript:

* **^getWeather(location)** will do this
* **time.js** plugin has these functions for today’s date:
* * **^getSeason()** returns season (spring, summer, fall, winter)
* * **^getDate()** returns date (3, January 2015)
* * **^getDateTomorrow()** returns tommorrow's date (4, January 2015)
* * **^getTime()** returns "The time is 9:00"
* * **^getTimeOfDay()** returns "morning", "afternoon" or "night"
* * **^getDayOfWeek()** returns day of week (Monday, Tuesday)
* * **^getMonth()** returns month (January)
* **math.js** plugin allows performing math functions
* * **^evaluateExpression(parameter)** returns "I think it is (answer)" or "What do I look like, a computer?" if not valid.
* * **^numToRoman(parameter)** returns "I think it is (the roman number)"
* * **^numToHex(parameter)** returns "I think it is (hex equivalent)"
* * **^numToBinary(parameter)** returns "I think it is (binary equivalent)"
* * **^numMissing(parameters)** returns "I think it is (number)" for a trigger like "what number is missing from 1, 3, 5, 7"
* * **^numSequence(parameters)** returns "I think it is N" to find a number missing from an arithmetic or geometric sequence


## Filter functions
Filters are used to filter out replies or triggers from being used. They are like using conditional logic in your app, and are actually functions (plugins) which return a TRUE or FALSE value. In the SuperScript Editor, filters have their own text box with an auto complete.
```
+ i am *1
- Yes, you are <cap>.               | ^functionX(true)
- You’re lying, you’re not <cap>!   | ^functionX(false)
```

In this example the ^function() is evaluated when we are making the decision to pick a reply. Lets see a real example based on one of the Loebner questions.
```
+ my name is <name>
- ^save(name,<cap1>)Nice to meet you, <cap1>!               | ^hasName(false)
- I know, you already told me your name!                    | ^hasName(true)
```
**^hasName** checks to see if we know the user’s name, and if we don’t, (false) then we save the name using the **^save function**, then say **Nice to meet you, Name!**. Then when we hit this trigger again, **^hasName(true)** will be filtered in, and reply with a cheeky remark, **I know, you already told me your name!**.

Filter functions are not just for replies, and they can be applied to triggers too:
```
+ I like *                | ^not(fish)
- I like <cap1>, too!
```

The syntax is identical to filters in replies, this function ^not(fish) will return false if the message contains the word fish.


## Out of bound data

We can pass extra metadata back to the client, using a specific function, **^addMessageProp(key,value)**. The reply object can have extra properties added on from any reply.
```
+ can you (text/sms) me the name of the place
- ^addMessageProp(medium,txt) The Canteen             | ^hasNumber(true)
- Can I have your phone number, please?               | ^hasNumber(false)
```

In the above example, if the user asks **Can you text me the name of the place?**, the system will check if the system has the user’s phone number (using the **^hasNumber** filter).

* If the user has a phone number, the generated reply object looks like this:
```
{ 
  string: "34345 Old Yale Rd.", 
  medium: "txt", 
  createdAt: "..." 
}
```

And is sent to user’s mobile phone number as text (if the system has this defined).
* If the user does not have a phone number, the reply will be **Can I have your phone number, please?**

The function can be used from any reply, or you can augment the message props variable directly from within any custom function:
``` this.message.props['key'] = value; ```

Another example can be found here, and returns the color as a HEX RGB value, updating the page background color. You can think of this channel as anything non-text or non-verbal (perhaps an avatar emoji or something else to represent mood etc.).

Another frequent case can be injecting HTML content in the reply:
```
+ show * car
- Here’s my car: ^addMessageProp(img,http://www.exoticspotter.com/images/19/18281.jpg)
```

Rendering these props should be addressed by the client layer (web interface, mobile app, SMS etc.)

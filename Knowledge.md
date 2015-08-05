This introduces a new element called **facts**. Facts are triples aiming to provide common knowledge to your bot. They can be also used in generating part of a reply, by replacing a word in the reply.
```
+ I like ~sport
- Really? Wow, I like ~sport, too!
```

In this example **~sport** is expanded in both the gambit and reply, and resolved to a sport defined either in wordnet or the fact DB. (For more technical details see sfacts).

## Concepts

Conceptnet is used differently than facts, and can provided actual replies. This lays in plugins at the moment (reason.js). This can be used to to address questions like **What is a X?** and **What is X used for?** or W**here would I put a X?**. It can also be used to resolve information too, like **What color is the sky?**.

## World knowledge
This is general shared or common knowledge.
Needs documentation

## Bot knowledge
This table represents things the bot knows about itself.
Needs documentation

## User knowledge
This table is filled by though conversation and using ^save(key,value) and ^createUserFact(s,p,o)
Needs documentation.


# Under the hood
SuperScript is quite different from other chatbot scripts, despite being inspired by RiveScript and Chatscript

### Architecture
* SuperScript is JavaScript only and runs only on Node.js
* It is Asynchronous top to bottom
* It has handles input differently, the input is converted into a message Object and processed a little differently. The message object contains various other things like parts of speech and words broken down by nouns, adverbs etc.
* The system is well tested
* The parsing is broken out into a completely separate step to speed up boot time and allow for other systems to plugin.

### Scripting
* wildcards are not captured
* added variable and exact length wildcards (from chatscript)
* triggers will try to match both raw input and lemmatized input (like chatscript)
* topics have flags for keeping gambits
* replies are exhausted by default but can be kept with a keep flag.
* Wordnet and concept expansion is built in.

Learning has been reimagined as well. The system supports fact triples, and their is a global database as well as a per user memory. The best place to see some examples of the scripting and how the features work is in the tests.

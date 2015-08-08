***
[[Introduction|Home]] — [[Triggers]] — [[Replies]] — [[Conversations]] — [[Topics]] — [[Plugins and Functions]] — **Knowledge** — [[Under the Hood]]
***


# Knowledge

This introduces a new element called **facts**. Facts are triples aiming to provide common knowledge to your bot. They can be also used in generating part of a reply, by replacing a word in the reply.
```
+ I like ~sport
- Really? Wow, I like ~sport, too!
```

In the above example `~sport` is expanded **in both the gambit and reply**, and resolved to a sport defined either in Wordnet or the facts DB. (For more technical details see [sfacts](https://github.com/silentrob/sfacts)).

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## Concepts

Conceptnet is used differently than facts, and can provided actual replies. This lays in plugins at the moment (reason.js). This can be used to to address questions like **What is a X?** and **What is X used for?** or W**here would I put a X?**. It can also be used to resolve information too, like **What color is the sky?**.

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## World knowledge

This is general shared or common knowledge.

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## Bot knowledge

This table represents things the bot knows about itself.

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## User knowledge

This table is filled with details about users (facts and variables) through conversations and using `^save(key,value)` and `^createUserFact(s,p,o)`

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

***
Continue to [[Under the Hood]]
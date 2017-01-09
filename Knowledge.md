***
[[Introduction|Home]] — [[Triggers]] — [[Replies]] — [[Conversations]] — [[Topics]] — [[Plugins and Functions]] — **Knowledge** — [[Under the Hood]]
***


# Knowledge

This introduces a new element called **facts**. Facts are triples aiming to provide common knowledge to your bot. They can be also used in generating part of a reply, by replacing a word in the reply.

```
+ I like ~sport
- Really? Wow, I like ~sport, too!
```

In the above example `~sport` is expanded **in both the gambit and reply**, and resolved to a sport defined either in Wordnet or the facts DB. (For more technical details see [sfacts](https://github.com/superscriptjs/sfacts)).

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## World knowledge

This is general shared or common knowledge.

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## Bot knowledge

This table represents things the bot knows about itself.

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

## User knowledge

This table is filled with details about users (facts and variables) through conversations and using `^save("key","value")` and `^createUserFact("subject","predicate","object")`

_![Warning](http://www.techspot.com/images2/buttons/info-red-icon.gif) Additional details & examples needed._

***
Continue to [[Under the Hood]]

***
[[Introduction|Home]] — [[Triggers]] — [[Replies]] — [[Conversations]] — [[Topics]] — [[Plugins and Functions]] — **Knowledge** — [[Under the Hood]]
***


# Knowledge

This introduces a new element called **facts**. Facts are triples aiming to provide common knowledge to your bot. They can be also used in generating part of a reply, by replacing a word in the reply.

Facts are used throughout SuperScript, in the script parser (ss-parse) and inside custom functions.

When passed into the parser, we allow terms to be expanded to be more expressive. For example:

```
+ I like ~sport
- Really? Wow, I like ~sport, too!
```

In the above example `~sport` is expanded **in both the gambit and reply**, and resolved to a sport defined either in Wordnet or the facts DB. (For more technical details see [sfacts](https://github.com/superscriptjs/sfacts)).

To use this part of the system, you first need to pass in some options to the superscript engine, specifically `factSystem` object literal with `importData` which is an array of files, and a `clean` boolean to tell superscript to reload the data on relad. We store the underlining fact data in MongoDB.

```
const superscript = require('superscript');
const options = {
  factSystem: {
    importData: [...],
    clean: true,
  },
  importFile: './data.json',
};

superscript.setup(options, (err, bot) => {
  botHandle(null, bot);
});
```

## Data Format
The fact system takes data in 2 formats, either as a table or concept hierarchy.

### Concepts
Concepts are defined like this:
`concept <name> (list_of_words_or_other_concepts)`

The file we store them in should end in `.top` ie: `sports.top`

```
concept: ~sport (~aerial_sports ~combat_sports ~equestrian_sports ~gymnastics ~minor_outdoor_activities ~mountain_sports ~precision_sports ~skate_sports ~sports_ball ~sports_raquet ~track_field_sport ~water_sports ~winter_sports ~wnsport  sport team )
```

All concept must start with a `~`.

We would then further define the linked concepts elsewhere in the file ie:
```
concept: ~combat_sports (aikido boxing capoeira fencing judo jujitsu jujutsu karate kendo kung_fu martial_art~1 shinjutsu sumo wrestling )
```
So when we use `~sport` in our script, we know the term could be one of aerial_sport, combat_sports, equestirian_sports etc.

Also, `~sport` does not match `sport` directly since it uses a isA relationship, so that term is also included in the top list.

### Tables

Table files should end in `.tbl` ie: `opptisites.tbl`

Tables have 2 sections, the header definition, and DATA here is an example of oppisites.tbl:
```
table: ~opposites (^arg1 ^arg2)
^createfact(^arg1 opposite ^arg2)
^createfact(^arg2 opposite ^arg1)
DATA:
taller shorter
longer shorter
smile frown
tall short
save spend
artifact natural_object
```

We first give the table a name and list say how many arguments we expect `table: ~opposites (^arg1 ^arg2)`
Then we define how the fact should be created `^createfact(^arg1 opposite ^arg2)` and `^createfact(^arg2 opposite ^arg1)`

`createfact` takes three arguments, but we only define 2, the subject and object. The verb is hard coded to `opposite`. We define two facts because we want to be able to key off the subject or object in either order.

The data section below is a space delimited list with `_` for spaces.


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

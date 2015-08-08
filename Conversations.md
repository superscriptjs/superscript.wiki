***
[[Introduction|Home]] — [[Triggers]] — [[Replies]] — **Conversations** — [[Topics]] — [[Plugins and Functions]] — [[Knowledge]] — [[Under the Hood]]
***

# Conversations

For conversation to really flow you need to have more then one exchange. We use a % command to recall the previous thing said and continue to build off of that.

```
+ * 
- What is your favorite color?

  + *1
  % What is your favorite color
  - <cap> is my favorite color, too.
```

Let's walk through this example:

1. The user says something, and this is matched by the `*` generic wildcard. The bot then replies with **What is your favorite color?**.
2. When the next input from the user comes into the system, we first check the history and see if the previous reply has more dialogue. This is noted by the `% What is your favorite color?` line in SuperScript.
3. We then pull the next trigger, in this case it is `*1*` meaning one word. The bot then replies with **<cap> is my favorite color, too!** (where <cap> is the user input).

Please note that:
* In the current version of SuperScript, the line with the previous reply match (the `%` line) comes after, and not before, the matching gambit with `+` command
* In conversations like this, we always try to match forward, but once there is no more matches we don't walk back up the tree, we reset back to the Random Topic. Also, `*` in conversation threads have the same weight as topic level `*` wildcards.

***
Continue to [[Topics]]
# Translator Tips

## Python String Formatting

msgid strings will frequently contain python formatting code. Generally, they look like one of the following:
* ```%s```
* ```%d```
* ```%(some_label)s```

Though (very rarely) they'll be a little more complicated ([full rules for Python formatting strings](http://docs.python.org/library/stdtypes.html#string-formatting))

These portions of the phrase need to be carried over into the translation.

Good:
```
msgid "My %(animal)s ate %(number)s apples"
msgstr "lorem epsum %(number)s foo bar biz bang %(animal)s dim dang durn"
```

Bad: Leaving one out
```
msgid "My %(animal)s ate %(number)s apples"
msgstr "lorem epsum foo bar biz bang %(animal)s dim dang durn"
```


Bad: Leaving off the final "s"
```
msgid "My %(animal)s ate %(number)s apples"
msgstr "lorem epsum %(number) foo bar biz bang %(animal) dim dang durn"
```


Bad: Forgetting a parentheses or percent sign
```
msgid "My %(animal)s ate %(number)s apples"
msgstr "lorem epsum (number)s foo bar biz bang %animal)s dim dang durn"
```

## Markdown

Some strings contain markdown, linking to other portions of the site. The link title can be changed, as needed, but the **destination should not be translated or modified**

Good:
```
msgid "Great! Now follow [this awesome link](/r/awesome)"
msgstr "lorem epsum foo bar biz bang [dim dang durn](/r/awesome)"
```

Bad: Translating the destination
```
msgid "Great! Now follow [this awesome link](/r/awesome)"
msgstr "lorem epsum foo bar biz bang [dim dang durn](/r/loremepsum)"
```
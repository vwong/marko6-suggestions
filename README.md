I'm trying to build a comma separated input field:
* when typing, a dropdown of suggestions will appear, allowing users to select their completion using tabs/arrows
* a comma will start a new word
* incorrect words will be highlighted using `<mark>`
* but otherwise, this is mostly a standard input that users can manipulate
* when users press and hold `meta` or `ctrl`, they can enter "delete mode", which allows them to quickly delete incorrect words with a click of a button (or they can just edit as normal)

Herein lies the bug:
* I've preloaded the input with 3 words `aaa,bbb,ccc`. I can delete easily `aaa` and `bbb`, but Marko crashes when trying to delete `ccc` with:

```
Uncaught TypeError: can't access property "replace", str is undefined

function stripSpacesAndPunctuation(str) {
  return str.replace(/[^\p{L}\p{N}]/gu, "");
}
```

[The offending line](https://github.com/marko-js/marko/blob/main/.sizes/dom.js#L116)

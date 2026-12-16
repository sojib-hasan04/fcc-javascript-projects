# String Transformer

A freeCodeCamp JavaScript workshop focused on modifying and repeating strings using built-in string methods and method chaining.

## What I Learned

- **String Immutability:** String methods like `replace()`, `replaceAll()`, and `repeat()` do not change the original string; they return a new string.
- **`replace(searchValue, newValue)`:** Case-sensitive and replaces only the first matching occurrence by default.
- **`replaceAll(searchValue, newValue)`:** Replaces every matching occurrence of the substring in the string.
- **`repeat(count)`:** Repeats a string a specified number of times without automatically adding spaces between repetitions.
- **String Concatenation:** Combining strings and variables using the `+` operator or template literals.
- **`trimEnd()` & Method Chaining:** Chaining `.trimEnd()` after `.repeat(3)` removes trailing whitespace at the end of the repeated string.

## Code Overview

- `originalString` & `replacedString`: Demonstrates replacing `"cats"` with `"dogs"` on the first match.
- `exampleSentence` & `dogsOnlySentence`: Demonstrates replacing all `"cats"` occurrences with `"dogs"`.
- `learningSentence`, `repeatedLove`, & `newSentence`: Demonstrates repeating `"love "`, trimming the trailing space with `trimEnd()`, and building the final sentence.

## Files

- [script.js](./script.js)

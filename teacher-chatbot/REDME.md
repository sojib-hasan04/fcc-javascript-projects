# Teacher Chatbot

A simple JavaScript console chatbot built during the freeCodeCamp JavaScript Certification. It introduces fundamental string operations through clear, step-by-step console messages.

## What I Learned

* **Variables (`let` & `camelCase`):** Declared and named variables like `botName`, `subject`, `topic`, and `lastCharacter` cleanly.
* **Template Literals (`` `${}` ``):** Inserted variable values directly inside backtick strings for readable output.
* **String Length (`.length`):** Measured the total number of characters in strings like `"JavaScript"` (`10`) and `"strings"` (`7`).
* **Bracket Notation & Zero-Based Indexing:** Accessed specific letters starting from index `0` (`subject[0]`, `subject[1]`), and retrieved the last letter dynamically with `subject[subject.length - 1]`.
* **Substring Search (`.indexOf()`):** Located the starting position of substrings (`"Learning"` at `0`, `"fun"` at `12`) and saw how case sensitivity returns `-1` when a match is not found (`"learning"`).
* **Console Output (`console.log()`):** Logged text, character positions, and search results to trace how the code executes.

## Sample Output

```text
Hi there!
My name is teacherBot.
Today, you will learn about strings in JavaScript.
Here is an example of using the length property on the word JavaScript.
10
Here is an example of using the length property on the word strings.
7
Here is an example of accessing the first letter in the word JavaScript.
J
Here is an example of accessing the second letter in the word JavaScript.
a
Here is an example of accessing the last letter in the word JavaScript.
t
Here are examples of finding the positions of substrings in the sentence.
0
12
-1
I hope you enjoyed learning today.
```
# Build a Sentence Maker

A project from the freeCodeCamp JavaScript Certification **Build a Sentence Maker** lab. In this lab, variables are declared with `let`, reassigned with new string values, and combined with a fixed story template to generate and log two different stories to the console.

## What I Learned

1. **Declaring variables with `let`:**
   - Declared `adjective`, `noun`, `verb`, `place`, `adjective2`, and `noun2` using `let` and assigned initial string values to each.
2. **Reassigning variable values:**
   - Updated the six variables for the second story without repeating `let`, assigning new string values directly by variable name.
   - Re-declaring the same variable name with `let` in the same scope causes an error because the variable already exists.
3. **Building dynamic sentences and logging output:**
   - Inserted variable values into the story template to create `firstStory` and `secondStory`, then printed both using `console.log()`.

## Ways to Build Sentences (Strings) in JavaScript

- **String Concatenation (`+`):** Joins text and variables using the `+` operator. Requires careful attention to spaces and quotation marks.
- **Template Literals (`` `...` ``):** Uses backticks and `${variableName}` to embed values cleanly inside a string. Commonly preferred in real-world code for readability and fewer spacing mistakes.
- **`.concat()` Method:** Appends strings together using a built-in string method.

## Code Explanation in My Own Words

- The six variables act as labeled containers holding individual words used to fill the story template.
- Using those initial words, `firstStory` is assembled and logged to the console.
- Reassigning the six variables changes their stored values for `secondStory`, while `firstStory` stays unchanged because it was already built earlier from the first set of values.
- In real-world web development, dynamic text assembly and updating variable state power things like user greetings, search results, notifications, and UI labels.

## Project Structure

- `script.js` — JavaScript solution for the lab
- `README.md` — Notes, concepts, and summary for this project
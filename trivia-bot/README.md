# What I Learned Today (JavaScript Trivia Bot)

## 1. Variables and Data Types (`const` and `let`)
* A variable is like a named box that stores a value.
* Text wrapped inside quotes (`""`) is called a **String**.
* `const` is used for values that should not be reassigned (such as `botName`, `botLocation`, or `favoriteLanguage`).
* `let` is used when a value needs to be updated or reassigned later (such as `codingFact`).
* When reassigning an existing `let` variable, you do not write `let` again—just `variableName = newValue`.

## 2. Logging Output to the Console (`console.log()`)
* `console.log()` prints messages or variable values to the console so you can check how your code runs.

## 3. Template Literals (`` `...${...}` ``)
* Backticks (`` ` ``) allow you to embed variables directly inside a string using `${variableName}`.
* Inside regular quotes (`""`), `${}` does not work—everything is treated as plain text.
* Using `${variableName}` injects the stored value of that variable into the sentence.

## 4. Real-World Applications
* **`let` for changing state:** Useful when data changes over time, such as a booking status moving from `"Pending"` to `"Confirmed"`.
* **`const` for fixed values:** Useful for values that should stay consistent across the app, such as a business name or currency.
* **Template literals for dynamic messages:** Useful for generating personalized messages or UI text (such as customer names, appointment times, or service details) without hardcoding separate lines for every case.
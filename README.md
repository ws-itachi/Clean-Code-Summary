# Clean Code (Robert C. Martin) - Summary

## Chapter 2: Meaningful Names

A name should say why something exists and how it is used. If a name needs a comment, it is not good enough.

- Use names that show intent.
- Avoid misleading names and names that differ only slightly.
- Choose names you can pronounce and search for.
- Classes are usually nouns, functions are usually verbs.
- Use one word for one idea (do not mix `get`, `fetch` and `retrieve`).

```js
// before
const d = 7;
// after
const daysSinceLastLogin = 7;
```

## Chapter 3: Functions

Functions should be small and do only one thing.

- Keep one level of abstraction inside a function.
- Prefer few arguments. Group them in an object when there are many.
- Avoid flag arguments (`true` / `false`) that change the behaviour.
- Avoid hidden side effects.
- Do not repeat yourself.

```js
// before
function register(user) {
  if (!user.email.includes("@")) throw new Error("Invalid email");
  database.save(user);
  mailer.send(user.email, "Welcome");
}
// after
function register(user) {
  validateEmail(user.email);
  saveUser(user);
  sendWelcomeEmail(user.email);
}
```

## Chapter 4: Comments

A comment does not fix bad code. It is better to rewrite the code so that it explains itself.

- Useful comments: legal notices, the reason behind a decision, warnings, TODOs.
- Bad comments: repeating the code, outdated information, commented-out code.
- Comments are often not updated, so they can become false.

```js
// before
// check if the user can vote
if (user.age >= 18 && user.isCitizen) {}
// after
if (canVote(user)) {}
```

## Chapter 6: Objects and Data Structures

Objects and data structures are opposites.

- An object hides its data and exposes behaviour.
- A data structure exposes its data and has little behaviour.
- With objects it is easy to add new types, but harder to add new functions.
- With data structures it is easy to add new functions, but harder to add new types.
- Law of Demeter: a module should talk to its close collaborators, not reach through them (`a.getB().getC().doSomething()`).

## Conclusion

Clean code is easy to read and easy to change. Good names, small functions, few comments and a clear choice between objects and data structures make teamwork easier.

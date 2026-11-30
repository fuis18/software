---
title: Dev Principles
subtitle: Fundamental software development principles
group: Universal Library
order: 17
summary: "Which principles keep code easy to change?"
---

## Principles

| Principle | Main use                                      |
| --------- | --------------------------------------------- |
| **KISS**  | Keep it simple                                |
| **YAGNI** | Don't anticipate features nobody asked for    |
| **DRY**   | Don't repeat logic                            |

### KISS (Keep It Simple, Stupid)

The simplest solution that works is almost always the best. Unnecessary complexity generates more bugs, more maintenance difficulty, and more development time.

```tsx
// ❌ Complex
const isEmpty = (arr) => (arr.length === 0 ? true : false);

// ✅ Simple
const isEmpty = (arr) => arr.length === 0;
```

### YAGNI (You Aren't Gonna Need It)

Don't implement features "just in case". Every feature added without being requested is code you have to maintain and test, and it can generate bugs.

```tsx
// ❌ "Just in case" — nobody asked to export to PDF
function generatePDF(data) {
  /* ... */
}

// ✅ Only what's needed now
function saveReport(data) {
  /* ... */
}
```

### DRY (Don't Repeat Yourself)

If the same logic appears in two places, extract it to a shared function or module. But careful: don't confuse code duplication with concept duplication — sometimes two things look alike but evolve differently.

```tsx
// ❌ Duplicated logic
function getUserName(user) {
  return user.firstName + " " + user.lastName;
}
function getFullUser(user) {
  return user.firstName + " " + user.lastName + " (" + user.email + ")";
}

// ✅ Reuse
function getUserName(user) {
  return user.firstName + " " + user.lastName;
}
function getFullUser(user) {
  return getUserName(user) + " (" + user.email + ")";
}
```

### SOLID

| Principle                   | When it matters                                              |
| --------------------------- | ------------------------------------------------------------ |
| **S** Single Responsibility | A change doesn't force you to touch unrelated responsibilities |
| **O** Open/Closed           | Extend behavior without editing existing code                |
| **L** Liskov                | Replace a type with its subtype without breaking its users   |
| **I** Interface Segregation | Keep a client from depending on methods it doesn't use        |
| **D** Dependency Inversion  | Swap implementations without touching the logic that uses them |

---
title: Dev Principles
subtitle: Principios fundamentales del desarrollo de software
group: Librerías
order: 17
summary: "¿Qué principios mantienen el código fácil de cambiar?"
---

## Principios

| Principio | Uso principal                             |
| --------- | ----------------------------------------- |
| **KISS**  | Mantenerlo simple                         |
| **YAGNI** | No anticipar features que aún no se piden |
| **DRY**   | No repetir lógica                         |

### KISS (Keep It Simple, Stupid)

La solución más simple que funcione es casi siempre la mejor. Complejidad innecesaria genera más bugs, más dificultad para mantener y más tiempo de desarrollo.

```tsx
// ❌ Complejo
const isEmpty = (arr) => (arr.length === 0 ? true : false);

// ✅ Simple
const isEmpty = (arr) => arr.length === 0;
```

### YAGNI (You Aren't Gonna Need No)

No implementes funcionalidades "por si acaso". Cada feature que se agrega sin que se pida es código que hay que mantener, testear y que puede generar bugs.

```tsx
// ❌ "Por si acaso" — nadie pidió exportar a PDF
function generatePDF(data) {
  /* ... */
}

// ✅ Solo lo que se necesita ahora
function saveReport(data) {
  /* ... */
}
```

### DRY (Don't Repeat Yourself)

Si la misma lógica aparece en dos lugares, extraerla a una función o módulo compartido. Pero cuidado: no confundir duplicación de código con duplicación de conceptos — a veces dos cosas parecen iguales pero evolucionan distinto.

```tsx
// ❌ Lógica duplicada
function getUserName(user) {
  return user.firstName + " " + user.lastName;
}
function getFullUser(user) {
  return user.firstName + " " + user.lastName + " (" + user.email + ")";
}

// ✅ Reutilizar
function getUserName(user) {
  return user.firstName + " " + user.lastName;
}
function getFullUser(user) {
  return getUserName(user) + " (" + user.email + ")";
}
```

### SOLID

| Principio                   | Cuándo importa                                               |
| --------------------------- | ------------------------------------------------------------ |
| **S** Single Responsibility | Un cambio no obliga a tocar responsabilidades distintas      |
| **O** Open/Closed           | Extender comportamiento sin editar el código existente       |
| **L** Liskov                | Sustituir un tipo por su subtipo sin romper a quien lo usa   |
| **I** Interface Segregation | Evitar que un cliente dependa de métodos que no usa          |
| **D** Dependency Inversion  | Cambiar implementaciones sin tocar la lógica que las consume |

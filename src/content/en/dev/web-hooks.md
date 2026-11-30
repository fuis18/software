---
title: Front Hooks
subtitle: React hooks and common patterns
group: Frontend - Web
order: 4
summary: "How to handle state and effects in components without repeating logic?"
---

## React hooks

| Hook            | Main use                                                                    |
| --------------- | --------------------------------------------------------------------------- |
| **useState**    | Manage a component's local state, triggering re-renders when it changes      |
| **useId**       | Generate unique IDs for forms (labels, inputs, aria)                         |
| **useRef**      | Store a value across renders without causing a re-render                     |
| **useContext**  | Read data from a Context Provider without prop drilling                      |
| **useMemo**     | Memoize the result of an expensive calculation so it isn't recomputed on every render |
| **useCallback** | Memoize a function so it isn't recreated on every render                     |

### useState

- Manages a component's local state
- Every `setState` call triggers a re-render

```tsx
const [count, setCount] = useState(0);
```

### useId

- Generates a unique ID per component instance
- Useful for linking `<label>` with `<input>` in forms
- Avoids ID collisions in apps with multiple instances of the same component

```tsx
const id = useId();
// <label htmlFor={id}>Email</label>
// <input id={id} type="email" />
```

### useRef

- Store a value that persists across renders
- Read and write that value at any time
- Without causing re-renders when it changes

```tsx
const inputRef = useRef<HTMLInputElement>(null);
// <input ref={inputRef} />
// inputRef.current.focus();
```

### Context (useContext)

- Provides global data to the whole app without passing props through every level
- Ideal for UI configuration, i18n, and themes

```tsx
const theme = useContext(ThemeContext);
```

> Context for global data that almost never changes (configuration, i18n). For dynamic state, see [Zustand](../web-lib-stack/).

### useMemo

- Memoizes the result of an expensive calculation
- Only recomputes when dependencies change
- Useful for costly filtering, sorting, or transformations

```tsx
const sortedItems = useMemo(() => {
  return items.sort((a, b) => a.name.localeCompare(b.name));
}, [items]);
```

### useCallback

- Memoizes a function so it isn't recreated on every render
- Avoids unnecessary re-renders in children that receive the function as a prop
- Use when the function is passed to a memoized component or as a useEffect dependency

```tsx
const handleSubmit = useCallback((data: FormData) => {
  sendToAPI(data);
}, []);
```

## Common patterns

### Debounce

Trigger the search only after a certain amount of time has passed, avoiding a request on every keystroke.

```tsx
function useDebounce<T>(value: T, delay: number): T {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);

  return debouncedValue;
}
```

### Persisting state

The same hook works for storing any value and for keeping a form from being lost on reload or after navigating away and back. The `use` prefix lets React validate its usage.

```tsx
function useLocalStorage<T>(key: string, initial: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initial;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// Form: same hook, its own key
const [form, setForm] = useLocalStorage("checkout-form", {
  name: "",
  email: "",
  address: "",
});
```

### Lazy Loading and Code Splitting

Splitting creates the chunks and lazy decides when to load them; together they move code out of the initial bundle.

```tsx
const Home = React.lazy(() => import("./pages/Home"));
const About = React.lazy(() => import("./pages/About"));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Home />
      <About />
    </Suspense>
  );
}
```

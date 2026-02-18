# ReactJS Hooks: Custom Hooks

Think of **Custom Hooks** as the "logic extractors" of React. They allow you to take repetitive component logic—like fetching data, managing a form, or tracking window size—and package it into a reusable function.

In short: **Hooks are for sharing logic, not state.** Every time you use a custom hook, all state and effects inside it are completely isolated.

---

## Why Use Custom Hooks?

1. **DRY (Don't Repeat Yourself):** Avoid horizontal redundancy across components.
2. **Clean Code:** Keeps your components focused on the UI (JSX) rather than complex calculations.
3. **Testability:** You can test the logic function independently of the UI.

---

## The "Rules of Hooks" Still Apply

Since a custom hook is just a function that calls other hooks, it must follow the same laws:

* **The "use" Prefix:** Your function name must start with `use` (e.g., `useAuth`, `useFetch`). This tells React (and your linter) that it's a hook.
* **Top Level Only:** Don’t call them inside loops, conditions, or nested functions.
* **Call from React Functions:** Only call them from React function components or other custom hooks.

---

## A Practical Example: `useWindowSize`

Imagine you need to change your layout based on the screen width in five different components. Instead of adding event listeners everywhere, you create a hook.

```javascript
import { useState, useEffect } from 'react';

function useWindowSize() {
  const [windowSize, setWindowSize] = useState({
    width: window.innerWidth,
    height: window.innerHeight,
  });

  useEffect(() => {
    const handleResize = () => {
      setWindowSize({
        width: window.innerWidth,
        height: window.innerHeight,
      });
    };

    window.addEventListener('resize', handleResize);
    
    // Clean up the listener on unmount
    return () => window.removeEventListener('resize', handleResize);
  }, []);

  return windowSize;
}

export default useWindowSize;

```

### How to use it in a component:

```javascript
function MyComponent() {
  const { width } = useWindowSize();

  return (
    <div>
      <h1>Screen Width: {width}</h1>
      {width < 768 ? <p>Mobile View</p> : <p>Desktop View</p>}
    </div>
  );
}

```

---

## Common Patterns for Custom Hooks

| Pattern | Use Case |
| --- | --- |
| **`useFetch`** | Handling API calls, loading states, and error handling in one place. |
| **`useLocalStorage`** | Syncing a state variable with the browser's local storage automatically. |
| **`useForm`** | Managing input values, validation, and submission logic. |
| **`useDebounce`** | Delaying a value update (great for search bars to limit API hits). |
| **`useAuth`** | Accessing the current user context and login/logout methods. |

---

### A quick tip on "Isolated State"

A common point of confusion: if `Component A` and `Component B` both use `useWindowSize`, **they do not share the same state.** Each time you call a custom hook, it creates a fresh instance of the state and effects inside it. If you need to share the actual *data* globally, you'd combine a custom hook with the **Context API**.

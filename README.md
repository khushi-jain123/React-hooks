## 🔹 1. `useState` – State Management (MOST USED)

Used to store and update component state.

```jsx
const [count, setCount] = useState(0);

setCount(count + 1);        // normal update
setCount(prev => prev + 1); // safe update
```

✅ Rules:

* State updates are **async**
* Never mutate state directly

---

## 🔹 2. `useEffect` – Side Effects (VERY IMPORTANT)

Used for API calls, subscriptions, timers, DOM effects.

```jsx
useEffect(() => {
  console.log("Component mounted");

  return () => {
    console.log("Cleanup");
  };
}, []);
```

### Dependency Patterns:

```jsx
useEffect(() => {}, []);          // run once (mount)
useEffect(() => {}, [data]);      // run when data changes
useEffect(() => {});              // run on every render
```

⚠️ Cleanup prevents **memory leaks**

---

## 🔹 3. `useContext` – Global State (No Prop Drilling)

Used for theme, auth, user info.

```jsx
const value = useContext(MyContext);
```

Steps:

1. Create Context
2. Wrap Provider
3. Consume with `useContext`

---

## 🔹 4. `useRef` – DOM Access & Persist Values

Does NOT cause re-render.

```jsx
const inputRef = useRef(null);

inputRef.current.focus();
```

Uses:

* Access DOM elements
* Store previous values
* Timers / intervals

---

## 🔹 5. `useMemo` – Performance Optimization

Prevents expensive recalculations.

```jsx
const result = useMemo(() => heavyCalculation(num), [num]);
```

Use when:

* Heavy computation
* Performance issue

❌ Don’t overuse

---

## 🔹 6. `useCallback` – Function Memoization

Prevents unnecessary re-renders of child components.

```jsx
const handleClick = useCallback(() => {
  setCount(c => c + 1);
}, []);
```

Best with:

* `React.memo`
* Passing functions as props

---

## 🔹 7. `useReducer` – Complex State Logic

Alternative to `useState`.

```jsx
const [state, dispatch] = useReducer(reducer, initialState);

dispatch({ type: "INCREMENT" });
```

Best for:

* Forms
* Multiple state updates
* Predictable logic

---

## 🔹 8. Custom Hooks – Reusable Logic ⭐

Create your own hook.

```jsx
function useFetch(url) {
  const [data, setData] = useState(null);
  return data;
}
```

Rules:

* Start with `use`
* Use hooks inside hooks

---

## 🔹 9. Rules of Hooks (INTERVIEW FAVORITE)

❌ Don’t use inside loops or conditions
✅ Only call at top level
✅ Only in React components or custom hooks

---

## 🔹 One-Line Comparison (Super Quick)

| Hook        | Purpose        |
| ----------- | -------------- |
| useState    | State          |
| useEffect   | Side effects   |
| useContext  | Global state   |
| useRef      | DOM / value    |
| useMemo     | Cache value    |
| useCallback | Cache function |
| useReducer  | Complex state  |
| Custom Hook | Reuse logic    |

---



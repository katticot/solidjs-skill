---
name: solidjs
description: |
  SolidJS framework development skill for building reactive web applications with fine-grained reactivity.
  Use when working with SolidJS projects including: (1) Creating components with signals, stores, and effects,
  (2) Implementing reactive state management, (3) Using control flow components (Show, For, Switch/Match),
  (4) Setting up routing with Solid Router, (5) Building full-stack apps with SolidStart,
  (6) Data fetching with createResource, (7) Context API for shared state, (8) SSR/SSG configuration.
  Triggers: solid, solidjs, solid-js, solid start, solidstart, createSignal, createStore, createEffect,
  createMemo, createResource, onMount, useParams, useNavigate, Solid Router, vite-plugin-solid.
---

# SolidJS

Solid compiles directly to real DOM nodes. Components execute **once**;
fine-grained signals drive all updates. No virtual DOM.

## Quick Decision Table

| You want to... | Use | Detail file |
|---|---|---|
| Hold a simple reactive value | `createSignal` | — |
| Run code when signals change | `createEffect` | — |
| Cache an expensive derived value | `createMemo` | — |
| Hold nested objects/arrays reactively | `createStore` | [API Ref] |
| Fetch async data (API calls) | `createResource` | [API Ref] |
| Run an effect only when specific deps change | `on()` | [API Ref] |
| Efficient per-item booleans in a list | `createSelector` | [API Ref] |
| DOM measurement before paint | `createRenderEffect` | [API Ref] |
| Conditionally show/hide markup | `<Show>` | — |
| Render a list of objects (keyed by identity) | `<For>` | — |
| Render a list of primitives (keyed by index) | `<Index>` | — |
| Multi-branch conditional rendering | `<Switch>/<Match>` | — |
| Load a component lazily | `lazy()` + `<Suspense>` | [API Ref] |
| Share state across deep component trees | Context API | [Patterns] |
| Build a full-stack app with SSR | SolidStart | [SolidStart] |
| Add client-side routing | Solid Router | [Routing] |
| Write component tests | `@solidjs/testing-library` | [Testing] |

## Signals — Basic State

```tsx
import { createSignal } from "solid-js";

const [count, setCount] = createSignal(0);

count();                          // read
setCount(1);                      // set directly
setCount(prev => prev + 1);       // functional update
```

## Effects — Side Effects

```tsx
import { createEffect, onCleanup } from "solid-js";

createEffect(() => {
  console.log("Count:", count()); // re-runs when count changes
});
```

**Rules:** Effects run after initial render. Never during SSR/hydration.
Always wrap cleanup in `onCleanup` inside the effect.

## Memos — Derived/Cached Values

```tsx
import { createMemo } from "solid-js";

const doubled = createMemo(() => count() * 2);
doubled(); // cached — only recalculates when count changes
```

## Stores — Complex State (quick syntax)

```tsx
import { createStore } from "solid-js/store";

const [state, setState] = createStore({ user: { name: "John" }, todos: [] });

setState("user", "name", "Jane");          // path syntax
setState("todos", t => [...t, newTodo]);   // array append
```

For `produce`, `reconcile`, `unwrap`, and `createMutable` — see [API Ref](references/api_reference.md).

## Components

```tsx
function Greeting(props: { name: string }) {
  return <h1>Hello, {props.name}</h1>;
}
```

**⚠️ Never destructure props at top level** — it breaks reactivity:
```tsx
// ❌ Bad  — destructured value freezes at first render
const { name } = props;

// ✅ Good — reads the reactive getter on every access
props.name
```

## Control Flow

```tsx
import { Show, For, Index, Switch, Match } from "solid-js";

// Conditional
<Show when={user()} fallback={<Login />}>
  <Dashboard user={user()} />
</Show>

// List of objects (reference-keyed) — `index` is a signal, `item` is a value
<For each={items()}>
  {(item, index) => <div>{index()}: {item.name}</div>}
</For>

// List of primitives (index-keyed) — `item` is a signal, `index` is a value
<Index each={items()}>
  {(item, index) => <input value={item().text} />}
</Index>

// Multi-branch
<Switch fallback={<Default />}>
  <Match when={state() === "loading"}><Loading /></Match>
  <Match when={state() === "error"}><Error /></Match>
</Switch>
```

## Lifecycle

```tsx
import { onMount, onCleanup } from "solid-js";

function MyComponent() {
  onMount(() => {
    window.addEventListener("resize", handleResize);
    onCleanup(() => window.removeEventListener("resize", handleResize));
  });
}
```

## Refs & Events

```tsx
let inputRef!: HTMLInputElement;   // undefined until mount

<input ref={inputRef} onInput={(e) => console.log(e.currentTarget.value)} />
```

## Project Setup

```bash
npm create solid@latest my-app
```

**vite.config.ts:**
```ts
import { defineConfig } from "vite";
import solid from "vite-plugin-solid";

export default defineConfig({ plugins: [solid()] });
```

## ⚠️ Anti-Patterns

1. **Destructuring props** — breaks reactivity
   ```tsx
   // ❌ const { name } = props;
   // ✅ props.name
   ```

2. **Reading signals outside tracking scope** — won't re-run
   ```tsx
   // ❌ console.log(count());                   // runs once, never again
   // ✅ createEffect(() => console.log(count())); // runs on every change
   ```

3. **Forgetting to call the signal getter** — passes the function, not the value
   ```tsx
   // ❌ <div>{count}</div>
   // ✅ <div>{count()}</div>
   ```

4. **Using `.map()` instead of `<For>`/`<Index>`** — loses DOM node stability
   ```tsx
   // ❌ {items().map(item => <div>{item.name}</div>)}
   // ✅ <For each={items()}>{(item) => <div>{item.name}</div>}</For>
   ```

5. **Placing side effects during render** — use `createEffect` or `onMount`

## Reference Files

Load these on-demand when you need deeper detail:

| File | When to load |
|------|-------------|
| [API Reference](references/api_reference.md) | Full signatures, options, every primitive and utility |
| [Patterns](references/patterns.md) | Compound components, forms, custom hooks, performance, a11y |
| [Routing](references/routing.md) | Solid Router: params, guards, actions, lazy routes |
| [SolidStart](references/solidstart.md) | Full-stack: SSR, API routes, auth, middleware, deployment |
| [Testing](references/testing.md) | `@solidjs/testing-library` setup and patterns |
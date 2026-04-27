# Testing SolidJS Components

## Setup

```bash
npm i -D @solidjs/testing-library @testing-library/user-event jsdom
```

**vite.config.ts** (add jsdom environment):
```ts
import { defineConfig } from "vite";
import solid from "vite-plugin-solid";

export default defineConfig({
  plugins: [solid()],
  test: {
    environment: "jsdom",
    globals: true,
  },
});
```

## Key Differences from React Testing Library

| React | SolidJS |
|-------|---------|
| `render(<Comp />)` | `render(() => <Comp />)` — **function returning JSX**, not JSX directly |
| `rerender(<Comp />)` triggers manually | Don't use `rerender` — reactivity handles re-renders automatically |
| Use `act()` for state updates | Not needed — `@solidjs/testing-library` wraps updates automatically |
| `screen.getByText(...)` | Same API (identical to DOM Testing Library) |
| `waitFor(() => ...)` | Same — for async resource resolution |

## Basic Test

```tsx
import { render, screen, fireEvent } from "@solidjs/testing-library";
import { createSignal } from "solid-js";

function Counter() {
  const [count, setCount] = createSignal(0);
  return (
    <button onClick={() => setCount((c) => c + 1)}>
      Count: {count()}
    </button>
  );
}

test("increments on click", async () => {
  render(() => <Counter />);
  const button = screen.getByRole("button");

  expect(button).toHaveTextContent("Count: 0");
  fireEvent.click(button);
  expect(button).toHaveTextContent("Count: 1");
});
```

## Testing with User Events (Recommended)

```tsx
import userEvent from "@testing-library/user-event";

test("user types and submits", async () => {
  const user = userEvent.setup();
  render(() => <LoginForm />);

  await user.type(screen.getByLabelText("Email"), "test@example.com");
  await user.click(screen.getByRole("button", { name: /login/i }));

  expect(screen.getByText(/welcome/i)).toBeInTheDocument();
});
```

## Testing with Context Providers

```tsx
function renderWithProviders(component: () => JSX.Element) {
  return render(() => (
    <ThemeProvider>
      <AuthProvider>
        {component()}
      </AuthProvider>
    </ThemeProvider>
  ));
}

test("shows user name when authenticated", () => {
  renderWithProviders(() => <Dashboard />);
  expect(screen.getByText("John Doe")).toBeInTheDocument();
});
```

## Testing Async Data (Resources)

```tsx
import { render, screen, waitFor } from "@solidjs/testing-library";
import { createResource } from "solid-js";

function UserProfile(props: { userId: string }) {
  const [user] = createResource(() => props.userId, fetchUser);
  return (
    <div>
      {user.loading && <span>Loading...</span>}
      {user.error && <span>Error: {user.error.message}</span>}
      {user() && <h1>{user().name}</h1>}
    </div>
  );
}

test("loads and displays user", async () => {
  render(() => <UserProfile userId="123" />);
  expect(screen.getByText("Loading...")).toBeInTheDocument();
  await waitFor(() => {
    expect(screen.getByRole("heading")).toHaveTextContent("John Doe");
  });
});
```

## Testing Routing Components

```tsx
import { MemoryRouter, Route } from "@solidjs/router";

test("renders user page with param", () => {
  render(() => (
    <MemoryRouter initialEntries={["/users/42"]}>
      <Route path="/users/:id" component={UserPage} />
    </MemoryRouter>
  ));
  expect(screen.getByText("User: 42")).toBeInTheDocument();
});
```

## Testing SolidStart Server Functions

```tsx
// Use vi.mock() to mock server functions in tests
import { vi } from "vitest";

vi.mock("~/lib/api", () => ({
  saveUser: vi.fn().mockResolvedValue({ id: "1", name: "Test" }),
}));
```

## Tips

- **Don't import `act`** — `@solidjs/testing-library` handles reactivity batching.
- **Use `screen.findBy*`** for async queries (returns a promise, retries until found).
- **`fireEvent`** works for simple clicks; **`userEvent`** is better for realistic sequences.
- **`MemoryRouter`** avoids needing a real browser URL for routing tests.
- **Always pass a function** to `render`: `render(() => <Comp />)`, not `render(<Comp />)`.
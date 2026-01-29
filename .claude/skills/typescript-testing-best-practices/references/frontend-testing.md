# Frontend Testing Best Practices

## Table of Contents
- [Separate UI from Functionality](#separate-ui-from-functionality)
- [Query by Stable Attributes](#query-by-stable-attributes)
- [Test Fully Rendered Components](#test-fully-rendered-components)
- [Avoid Sleeping](#avoid-sleeping)
- [Monitor Network Performance](#monitor-network-performance)
- [Stub Backend APIs](#stub-backend-apis)
- [Few End-to-End Tests](#few-end-to-end-tests)
- [Reuse Login Credentials in E2E](#reuse-login-credentials-in-e2e)
- [Smoke Test](#smoke-test)
- [Tests as Documentation](#tests-as-documentation)
- [Visual Regression Testing](#visual-regression-testing)

---

## Separate UI from Functionality

Extract data from markup abstractly. Assert on pure data, not HTML/CSS details:

```typescript
test("when users-list shows only VIP, should display VIP members", () => {
  const allUsers: User[] = [
    { id: 1, name: "Yoni Goldberg", vip: false },
    { id: 2, name: "John Doe", vip: true },
  ];

  const { getAllByTestId } = render(
    <UsersList users={allUsers} showOnlyVIP={true} />
  );

  const renderedUsers = getAllByTestId("user").map((el) => el.textContent);
  const expectedVIPs = allUsers
    .filter((u) => u.vip)
    .map((u) => u.name);

  expect(renderedUsers).toEqual(expectedVIPs);
});
```

## Query by Stable Attributes

Use `data-testid` attributes, never CSS classes or DOM structure:

```tsx
// Component
<span data-testid="errorsLabel">{value}</span>

// Test
const { getByTestId } = render(<DashboardMetric value={undefined} />);
expect(getByTestId("errorsLabel")).toHaveTextContent("0");
```

## Test Fully Rendered Components

Prefer full rendering over shallow rendering. Test like users interact. Only replace child components when they significantly slow tests (e.g., animations):

```typescript
test("when clicked to show filters, filters are displayed", () => {
  const { getByRole, getByText } = render(<Calendar showFilters={false} />);

  fireEvent.click(getByRole("button"));

  expect(getByText("Choose Filters")).toBeInTheDocument();
});
```

## Avoid Sleeping

Use framework-provided async utilities instead of `setTimeout` or `sleep`:

```typescript
// Bad
await new Promise((r) => setTimeout(r, 1000));

// Good: @testing-library/dom
await waitFor(() => {
  expect(getByText("the lion king")).toBeInTheDocument();
});

// Good: Cypress
cy.get("#show-products").click();
cy.wait("@products");
```

## Monitor Network Performance

Use Lighthouse, PageSpeed Insights, and production monitors. Track page load time, First Meaningful Paint, and Time to Interactive (TTI). Integrate into CI where possible.

## Stub Backend APIs

In component/unit tests, stub all backend APIs to prevent flakiness and improve speed:

```typescript
import nock from "nock";

test("when no products exist, show appropriate message", async () => {
  nock("http://api").get("/products").reply(404);

  const { getByTestId } = render(<ProductsList />);

  await waitFor(() => {
    expect(getByTestId("no-products-message")).toBeTruthy();
  });
});
```

## Few End-to-End Tests

Keep 1-10 full-system E2E tests covering integration and deployment validation. These catch backend-frontend contract mismatches and deployment failures. Use Playwright or Cypress.

## Reuse Login Credentials in E2E

Login once in `beforeAll`, store the token, reuse across tests:

```typescript
let authToken: string;

beforeAll(async () => {
  const response = await request.post("/login", {
    username: process.env.TEST_USERNAME,
    password: process.env.TEST_PASSWORD,
  });
  authToken = response.data.token;
});

beforeEach(async ({ page }) => {
  await page.addInitScript((token: string) => {
    window.localStorage.setItem("token", token);
  }, authToken);
});
```

## Smoke Test

One E2E test that visits all major pages catches packaging, deployment, and routing issues:

```typescript
test("smoke: all major pages load", async ({ page }) => {
  await page.goto("/home");
  await expect(page.locator("text=Home")).toBeVisible();

  await page.goto("/login");
  await expect(page.locator("text=Login")).toBeVisible();

  await page.goto("/about");
  await expect(page.locator("text=About")).toBeVisible();
});
```

## Tests as Documentation

Use BDD-style frameworks (Cucumber) for stakeholder-readable tests. Use Storybook for visual component documentation showing various states and inputs.

## Visual Regression Testing

Use automated visual comparison tools (Playwright visual comparisons, Percy, Applitools) to catch layout regressions that functional tests miss:

```typescript
test("todo list visual check", async ({ page }) => {
  await page.goto("/todos");
  await expect(page).toHaveScreenshot("empty-todos.png");

  await page.fill('[data-testid="new-todo"]', "Clean room");
  await page.press('[data-testid="new-todo"]', "Enter");
  await expect(page).toHaveScreenshot("one-todo.png");
});
```

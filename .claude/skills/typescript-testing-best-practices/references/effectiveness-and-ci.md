# Test Effectiveness & CI Quality Measures

## Table of Contents
- [Coverage Target: ~80%](#coverage-target-80)
- [Inspect Coverage Reports](#inspect-coverage-reports)
- [Mutation Testing](#mutation-testing)
- [Test Linters](#test-linters)
- [Enrich Linters](#enrich-linters)
- [Local Developer CI](#local-developer-ci)

---

## Coverage Target: ~80%

Aim for ~80% code coverage as a practical threshold. Configure CI to enforce minimums and detect decreases:

```json
// vitest.config.ts or jest.config.ts coverage thresholds
{
  "coverageThreshold": {
    "global": {
      "branches": 80,
      "functions": 80,
      "lines": 80,
      "statements": 80
    }
  }
}
```

Coverage is necessary but not sufficient — it measures lines visited, not behavior verified.

## Inspect Coverage Reports

Review reports to find untested critical paths. High coverage percentage alone is misleading — check that business-critical flows (payment, auth, data mutations) are covered, not just utility code.

## Mutation Testing

Use Stryker to measure actual test effectiveness. It intentionally introduces bugs ("mutations") and checks whether tests catch them:

```typescript
// Original code
function addNewOrder(order: Order): { approved: boolean } {
  logger.log(`Adding order ${order}`);
  DB.save(order);
  Mailer.sendMail(order.assignee, `New order: ${order}`);
  return { approved: true };
}

// Bad test: 100% coverage, 0% bug detection
it("test addNewOrder", () => {
  addNewOrder({ assignee: "john@mail.com", price: 120 });
  // No assertions — mutations survive
});

// Good test: mutations get killed
it("when adding valid order, should return approved and persist", async () => {
  const order: Order = { assignee: "john@mail.com", price: 120 };

  const result = addNewOrder(order);

  expect(result.approved).toBe(true);
  expect(DB.save).toHaveBeenCalledWith(order);
  expect(Mailer.sendMail).toHaveBeenCalledWith(
    "john@mail.com",
    expect.stringContaining("New order")
  );
});
```

Install and configure Stryker for TypeScript:
```bash
npx stryker init  # select TypeScript + your test runner
npx stryker run
```

## Test Linters

Use ESLint plugins to catch test code issues:
- `eslint-plugin-vitest` or `eslint-plugin-jest` — warn on missing assertions, skipped tests, invalid descriptions
- `eslint-plugin-testing-library` — enforce best practices for Testing Library queries

```typescript
// Caught by linter: no-setup-in-describe
describe("Too short", () => {
  const token = userService.getDefaultToken(); // error: use hooks instead
  it("Some test", () => {}); // error: description too vague
});

it.skip("Skipped test", () => {}); // error: no-skipped-tests
```

## Enrich Linters

Extend ESLint beyond defaults with specialized plugins:
- `eslint-plugin-promise` — catch unresolved promises
- `@typescript-eslint/eslint-plugin` — TypeScript-specific rules
- `eslint-plugin-security` — detect regex DoS, unsafe patterns
- `eslint-plugin-import` — enforce module conventions

Abort CI builds on lint failures.

## Local Developer CI

Enable developers to run the full quality pipeline locally. Use npm scripts with `concurrently` and git hooks:

```json
{
  "scripts": {
    "test": "vitest run",
    "lint": "eslint . --ext .ts,.tsx",
    "typecheck": "tsc --noEmit",
    "audit": "npm audit",
    "quality": "concurrently \"npm:test\" \"npm:lint\" \"npm:typecheck\" \"npm:audit\""
  }
}
```

Use `husky` + `lint-staged` to run checks on pre-commit/pre-push:
```bash
npx husky init
echo "npm run quality" > .husky/pre-push
```

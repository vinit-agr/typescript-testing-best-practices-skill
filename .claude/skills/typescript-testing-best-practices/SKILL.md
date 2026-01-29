---
name: typescript-testing-best-practices
description: >
  Comprehensive guide for writing high-quality tests in TypeScript codebases.
  Use this skill when writing, reviewing, or improving tests for TypeScript/Node.js
  applications. Covers test anatomy (naming, structure, assertions, test doubles),
  backend integration testing, frontend component testing, coverage measurement,
  and CI quality practices. Apply when: (1) writing new unit/integration/E2E tests,
  (2) reviewing test code quality, (3) setting up testing infrastructure,
  (4) improving test reliability or coverage, (5) debugging flaky tests,
  (6) structuring test suites for TypeScript projects.
---

# TypeScript Testing Best Practices

## The Golden Rule

Design tests for lean comprehension. Tests are not production code — keep them short, flat, and instantly understandable. A reader should grasp intent without mental gymnastics. Prefer System 1 thinking (effortless) over System 2 (complex). Every technique adopted should earn its place through ROI.

## Test Anatomy (Core Practices)

### Three-Part Test Names

Every test name must communicate: (1) what is being tested, (2) the scenario, (3) the expected result.

```typescript
describe("ProductsService", () => {
  describe("addNewProduct", () => {
    it("when no price is specified, then the product status is pending approval", () => {
      const newProduct = new ProductService().add({ name: "Widget" });
      expect(newProduct.status).toBe("pendingApproval");
    });
  });
});
```

### AAA Pattern

Structure every test as Arrange, Act, Assert with clear visual separation:

```typescript
describe("CustomerClassifier", () => {
  it("when customer spent more than 500, should classify as premium", () => {
    // Arrange
    const customer: Customer = { spent: 505, joined: new Date(), id: 1 };
    vi.spyOn(dataAccess, "getCustomer").mockResolvedValue({
      id: 1,
      classification: "regular",
    });

    // Act
    const classification = customerClassifier.classify(customer);

    // Assert
    expect(classification).toBe("premium");
  });
});
```

### BDD-Style Assertions

Use declarative `expect` chains, never imperative conditional logic in assertions:

```typescript
// Bad: imperative assertion logic
const allAdmins = getUsers({ adminOnly: true });
let admin1Found = false;
allAdmins.forEach((user) => {
  if (user === "user1") throw new Error("Non-admin found");
  if (user === "admin1") admin1Found = true;
});
if (!admin1Found) throw new Error("Admin not found");

// Good: declarative
const allAdmins = getUsers({ adminOnly: true });
expect(allAdmins).toContain("admin1");
expect(allAdmins).toContain("admin2");
expect(allAdmins).not.toContain("user1");
```

### Black-Box Testing Only

Test public methods and observable behavior. Never test private methods or internal state — it creates fragile tests that break on refactoring even when behavior is correct.

```typescript
// Bad: testing internal method
expect(new ProductService().calculateVATAdd(0).finalPrice).toBe(0);

// Good: testing public behavior
expect(new ProductService().getPrice(productId)).toBe(expectedPrice);
```

### Prefer Stubs and Spies Over Mocks

Use test doubles only for behaviors in requirements. Stubs simulate responses; spies verify observable side-effects. Avoid mocks that assert internal call signatures.

```typescript
// Bad: mock verifying internals
const dalMock = vi.spyOn(DAL, "deleteProduct");
new ProductService().deleteProduct(product);
expect(dalMock).toHaveBeenCalledWith(DBConfig, product, true, false);

// Good: spy verifying observable side-effect
const emailSpy = vi.spyOn(Emailer.prototype, "sendEmail");
new ProductService().deleteProduct(product);
expect(emailSpy).toHaveBeenCalledOnce();
```

### Use Realistic Input Data

Use libraries like `@faker-js/faker` instead of placeholder values like "Foo":

```typescript
import { faker } from "@faker-js/faker";

it("when adding a valid product, should succeed", () => {
  const result = addProduct(
    faker.commerce.productName(),
    faker.number.int({ min: 1, max: 1000 })
  );
  expect(result).toBe(true);
});
```

### Property-Based Testing

Use `fast-check` to automatically test many input combinations:

```typescript
import fc from "fast-check";

describe("ProductService", () => {
  it("adding product with valid properties always succeeds", () => {
    fc.assert(
      fc.property(fc.integer(), fc.string(), (id: number, name: string) => {
        expect(addNewProduct(id, name).status).toBe("approved");
      })
    );
  });
});
```

### Short Inline Snapshots Only

Use inline snapshots of 3-7 lines. Never use large external snapshot files:

```typescript
// Good: focused inline snapshot
const menu = renderPage().content.menu;
expect(menu).toMatchInlineSnapshot(`
  <ul>
    <li>Home</li>
    <li>About</li>
    <li>Contact</li>
  </ul>
`);
```

### Highlight Important Test Data

Extract repetitive boilerplate to factories, but explicitly pass values that affect the test outcome:

```typescript
// Bad: mystery guest — why expect 409?
const request = testHelpers.factorTransfer();
const response = await transferService.transfer(request);
expect(response.status).toBe(409);

// Good: cause is obvious
const request = testHelpers.factorTransfer({
  userCredit: 100,
  transferAmount: 200,
});
const response = await transferService.transfer(request);
expect(response.status).toBe(409);
```

### Expect Errors Directly

Use framework-native error assertions, not try-catch:

```typescript
// Bad
try {
  await addNewProduct({});
} catch (error) {
  expect((error as AppError).code).toBe("InvalidInput");
}

// Good
await expect(addNewProduct({})).rejects.toThrow(
  expect.objectContaining({ code: "InvalidInput" })
);
```

### Tag and Categorize Tests

Tag tests for selective execution and use hierarchical `describe` blocks (at least 2 levels):

```typescript
describe("TransferService", () => {
  describe("when no credit #sanity", () => {
    it("then the response status should be declined", () => {});
    it("then it should send email to admin", () => {});
  });
});
```

## Reference Guides

For domain-specific best practices, read the appropriate reference file:

- **Backend testing** (component tests, contract tests, middleware isolation, HTTP interception, data management, chaos testing): Read [references/backend-testing.md](references/backend-testing.md)
- **Frontend testing** (component rendering, DOM queries, async patterns, E2E, visual regression): Read [references/frontend-testing.md](references/frontend-testing.md)
- **Test effectiveness & CI** (coverage targets, mutation testing, test linters, CI quality gates): Read [references/effectiveness-and-ci.md](references/effectiveness-and-ci.md)

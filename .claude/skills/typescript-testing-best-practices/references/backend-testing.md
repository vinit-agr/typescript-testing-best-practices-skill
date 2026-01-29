# Backend Testing Best Practices

## Table of Contents
- [Enrich Your Testing Portfolio](#enrich-your-testing-portfolio)
- [Component Testing](#component-testing)
- [Contract Testing](#contract-testing)
- [Middleware Testing in Isolation](#middleware-testing-in-isolation)
- [Static Analysis Tools](#static-analysis-tools)
- [Chaos Engineering](#chaos-engineering)
- [Avoid Global Test Fixtures](#avoid-global-test-fixtures)
- [Data Cleanup Strategy](#data-cleanup-strategy)
- [HTTP Interception](#http-interception)
- [Test Response Schema](#test-response-schema)
- [Integration Corner Cases](#integration-corner-cases)
- [Test Five Outcomes](#test-five-outcomes)

---

## Enrich Your Testing Portfolio

Go beyond the unit test pyramid. Match testing types to your application's actual risk profile. An integration-heavy microservice needs more component/contract tests than unit tests. Consider:
- Component testing (API-level, real DB, stubbed externals)
- Contract testing (PACT or API typing)
- Mutation testing (Stryker)
- Chaos engineering
- Static analysis

## Component Testing

Test microservices at the API level with real databases (or in-memory equivalents) but stub external services. This provides the best coverage-to-effort ratio.

```typescript
import request from "supertest";
import { app } from "../app";

describe("POST /api/orders", () => {
  it("when valid order submitted, should return 200 with approval", async () => {
    const response = await request(app)
      .post("/api/orders")
      .send({ userId: 1, productId: 2, mode: "approved" });

    expect(response.status).toBe(200);
    expect(response.body).toMatchObject({
      id: expect.any(Number),
      mode: "approved",
    });
  });
});
```

## Contract Testing

Use PACT or shared TypeScript type packages to detect server-client API mismatches early. The API provider publishes types; consumers validate against them at build time.

## Middleware Testing in Isolation

Test Express/Koa middleware as pure functions using mock HTTP objects — no server startup needed:

```typescript
import httpMocks from "node-mocks-http";
import { authMiddleware } from "./middleware";

test("request without auth header returns 403", () => {
  const request = httpMocks.createRequest({
    method: "GET",
    url: "/user/42",
    headers: { authentication: "" },
  });
  const response = httpMocks.createResponse();

  authMiddleware(request, response, vi.fn());

  expect(response.statusCode).toBe(403);
});
```

## Static Analysis Tools

Use SonarQube or Code Climate to detect code smells, duplications, and complexity. Integrate into CI to enforce quality gates.

## Chaos Engineering

Test resilience under infrastructure stress — memory overload, process crashes, event loop blocking. Use tools like `node-chaos` for Node.js-specific chaos or Kubernetes-level tools like `kube-monkey` for distributed systems.

## Avoid Global Test Fixtures

Each test must create its own data. Never rely on shared seed data:

```typescript
// Bad: relies on seeded "Portal" data
it("when updating site name, should succeed", async () => {
  const site = await SiteService.getSiteByName("Portal");
  const result = await SiteService.changeName(site, "newName");
  expect(result).toBe(true);
});

// Good: test creates its own data
it("when updating site name, should succeed", async () => {
  const site = await SiteService.addSite({ name: "siteForUpdateTest" });
  const result = await SiteService.changeName(site, "newName");
  expect(result).toBe(true);
});
```

## Data Cleanup Strategy

Prefer **after-all** cleanup over after-each. After-all works natively in multi-process mode, keeps data available for debugging, and resembles production more closely. Each test should query for its own specific records rather than assuming empty tables.

```typescript
// global-teardown.ts
export default async function (): Promise<void> {
  await new OrderRepository().cleanup();
}
```

## HTTP Interception

Isolate components by intercepting outgoing HTTP with `nock` or `msw`. Simulate various responses without hitting real APIs:

```typescript
import nock from "nock";

beforeEach(() => {
  nock("http://localhost/user")
    .get("/1")
    .reply(200, { id: 1, name: "John" });
});
```

## Test Response Schema

When response data is dynamic (IDs, dates), verify field existence and types:

```typescript
test("when adding valid order, should return approval with correct schema", async () => {
  const response = await apiClient.post("/order", validOrder);

  expect(response).toMatchObject({
    status: 200,
    data: {
      id: expect.any(Number),
      mode: "approved",
    },
  });
});
```

## Integration Corner Cases

Test beyond happy/sad paths. Include network anomalies — timeouts, slow responses, circuit breaker behavior:

```typescript
test("when user service returns 503 and retry is applied, order succeeds", async () => {
  nock("http://localhost/user").get("/1").reply(503, undefined, {
    "Retry-After": "100",
  });
  nock("http://localhost/user").get("/1").reply(200, { id: 1, name: "John" });

  const response = await apiClient.post("/order", {
    userId: 1,
    productId: 2,
    mode: "approved",
  });

  expect(response.status).toBe(200);
});
```

## Test Five Outcomes

For every action, verify these five potential outcomes:

1. **Response** — data correctness, schema, HTTP status
2. **New state** — publicly accessible data changes (DB records)
3. **External calls** — outgoing HTTP, SMS, email, payment charges
4. **Message queues** — messages published to queues/topics
5. **Observability** — correct error handling, logging, metrics

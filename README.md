# TypeScript Testing Best Practices — Claude Code Skill

A comprehensive [Claude Code](https://docs.anthropic.com/en/docs/claude-code) skill that provides best practices for writing high-quality tests in TypeScript codebases. Based on [JavaScript Testing Best Practices](https://github.com/goldbergyoni/javascript-testing-best-practices) by Yoni Goldberg, adapted for TypeScript with modern tooling (Vitest, Playwright, `@faker-js/faker`, `fast-check`).

## What This Skill Does

When activated, this skill equips Claude Code with deep knowledge of testing best practices across three layers:

### Core Test Anatomy (always loaded)
The main `SKILL.md` covers the golden rule and 11 foundational practices that apply to every test you write:

- **Three-part test names** — what, scenario, expected result
- **AAA pattern** — Arrange, Act, Assert structure
- **BDD-style assertions** — declarative `expect` over imperative logic
- **Black-box testing** — test public behavior, not internals
- **Stubs & spies over mocks** — reduce coupling to implementation
- **Realistic input data** — `@faker-js/faker` over `"Foo"`
- **Property-based testing** — `fast-check` for input permutations
- **Inline snapshots** — short, focused, no external files
- **Highlight important test data** — avoid the "mystery guest" anti-pattern
- **Expect errors directly** — framework-native assertions, not try-catch
- **Tag & categorize tests** — hierarchical `describe` blocks, grep-friendly tags

### Domain-Specific References (loaded on demand)
Three reference files provide deeper guidance, loaded only when relevant:

| File | Covers |
|------|--------|
| `references/backend-testing.md` | Component tests, contract tests, middleware isolation, HTTP interception (nock/msw), data fixtures, cleanup strategies, chaos engineering, testing five outcomes |
| `references/frontend-testing.md` | DOM queries by `data-testid`, full rendering vs shallow, async patterns (no sleeping), stubbing APIs, E2E strategy, login reuse, smoke tests, visual regression |
| `references/effectiveness-and-ci.md` | ~80% coverage targets, coverage report inspection, mutation testing (Stryker), test linters (eslint-plugin-vitest), enriched ESLint configs, local developer CI pipelines |

## Skill Structure

```
.claude/skills/typescript-testing-best-practices/
├── SKILL.md                                # Core practices — always loaded when skill triggers
└── references/
    ├── backend-testing.md                  # Backend/API testing (12 practices)
    ├── frontend-testing.md                 # Frontend/component testing (11 practices)
    └── effectiveness-and-ci.md             # Coverage, mutation testing, CI (6 practices)
```

## Installation

### Option A: Project-Level (recommended for teams)

Clone this repo and the skill is already at `.claude/skills/typescript-testing-best-practices/`. Any Claude Code session opened in this project will have the skill available automatically.

```bash
git clone https://github.com/vinit-agr/typescript-testing-best-practices-skill.git
cd typescript-testing-best-practices-skill
# Open Claude Code — the skill is automatically detected
```

To add it to an existing project, copy the skill folder:

```bash
mkdir -p your-project/.claude/skills
cp -r path/to/this-repo/.claude/skills/typescript-testing-best-practices your-project/.claude/skills/
```

### Option B: User-Level (available in all projects)

Install the skill globally so it's available in every Claude Code session:

```bash
cp -r .claude/skills/typescript-testing-best-practices ~/.claude/skills/
```

### Option C: Install the `.skill` package

If a `.skill` file is available (generated via `package_skill.py`), you can install it directly through Claude Code's plugin/skill management.

## Usage

Once installed, the skill activates automatically when you ask Claude Code to write or review tests. You can also invoke it explicitly:

```
/typescript-testing-best-practices
```

Example prompts that trigger this skill:

- "Write tests for the UserService class"
- "Review this test file for best practices"
- "Set up Vitest with coverage thresholds for this project"
- "Help me test this Express middleware"
- "Add E2E tests using Playwright"

## Credits

- Testing practices based on [JavaScript Testing Best Practices](https://github.com/goldbergyoni/javascript-testing-best-practices) by [Yoni Goldberg](https://github.com/goldbergyoni) (50+ practices, 6 sections)
- Adapted for TypeScript with modern tooling conventions
- Packaged as a Claude Code skill using the [skill-creator](https://github.com/anthropics/claude-code) framework

## License

MIT

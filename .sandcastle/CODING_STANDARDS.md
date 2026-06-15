# Coding Standards

Replace this file with your project's actual coding standards. The agent reads this during code review and implementation.

## Core principles

- Prefer explicit over implicit
- No dead code — remove what isn't used
- Functions do one thing
- Names describe intent, not implementation

## TypeScript

- Strict mode required (`"strict": true` in tsconfig)
- No `any` — use `unknown` and narrow it
- Prefer `const` over `let`; never `var`
- Zod for runtime validation at system boundaries

## Testing

- Tests verify observable behavior through public interfaces, not implementation details
- Mock only at system boundaries (external APIs, filesystem, time)
- TDD workflow: RED → GREEN → REFACTOR

## Git

- Conventional commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`, `chore:`
- One logical change per commit
- Commit messages explain *why*, not just *what*

# Tasks — hello-cli

A tiny CLI that says hello. Completes in ~2 minutes.

## Demo Tasks

### T1: Initialize project @codex
**Artifacts:** package.json, tsconfig.json, src/
**Commit:** `chore: initialize project`

Create a minimal TypeScript Node.js project:
- package.json with typescript as dev dependency
- tsconfig.json targeting ES2022, NodeNext modules
- src/ directory
- .gitignore for node_modules and dist

Keep it minimal — no test framework, no linting.

### T2: Create hello function @codex
**Depends:** T1
**Artifacts:** src/hello.ts
**Commit:** `feat: add hello function`

Create src/hello.ts with:
```typescript
export function hello(name: string): string {
  return `Hello, ${name}!`;
}
```

That's it. Just this one function.

### T3: Create CLI entry point @codex
**Depends:** T2
**Artifacts:** src/cli.ts
**Commit:** `feat: add CLI entry point`

Create src/cli.ts that:
1. Reads first argument as name (default: "World")
2. Calls hello() and prints result
3. Add "bin" field to package.json pointing to dist/cli.js
4. Add build script: `tsc`

Example usage after build:
```bash
npx tsx src/cli.ts Alice  # prints: Hello, Alice!
```

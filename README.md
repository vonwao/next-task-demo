# next-task Demo

> See next-task in action in 2 minutes.

This repo demonstrates [next-task](https://github.com/vonwao/next-task) — a task queue for AI coding agents.

## Prerequisites

- [Codex CLI](https://github.com/openai/codex) installed and logged in
- [next-task](https://github.com/vonwao/next-task) installed

## Run the Demo

```bash
git clone https://github.com/vonwao/next-task-demo.git
cd next-task-demo
next loop
```

Watch as 3 tasks complete automatically:

1. **T1:** Initialize TypeScript project
2. **T2:** Create hello function  
3. **T3:** Create CLI entry point

Each task produces a clean commit.

## After It Runs

```bash
git log --oneline
# abc1234 feat: add CLI entry point
# def5678 feat: add hello function
# ghi9012 chore: initialize project

npx tsx src/cli.ts Alice
# Hello, Alice!
```

## Learn More

- [next-task documentation](https://vonwao.github.io/next-task/)
- [TASKS.md in this repo](TASKS.md) — see how tasks are defined

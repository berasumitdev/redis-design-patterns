# Rules for this repository

My public Redis notes. Claude Code reads this file at the start of every session, so these rules count for every change. To change a rule, edit this file.

## Every time something changes

1. **Update `README.md` in the same commit.** A new pattern gets a row in the table, and the number of patterns in the text changes too. If you test with another version, change "How it was tested".
2. **Check the links** on every page you touched, also the jumps inside a page (`#…`).
3. **Think of the other pages.** The README of my `learnings` repository and the Learning page of my portfolio (`src/data/learning.ts`) describe these notes. Tell me when they need a change.

## How the files look

- `study-guide.md` is the complete guide. Each pattern is one file with the next number: `Pattern_09_Name.md`.
- Every pattern file has the same parts: the problem, "Architecture" with a diagram, the code, "Core design decisions", the classic race or trap, a comparison table, and "Interview Helper".
- Lines that start with `>` are commands for `redis-cli`. A code block that starts with a file name, like `// lock.js`, is a complete file for Node.js with the official `redis` package.
- Run every command and script against a real Redis before you write it down. Say openly what wasn't tested.
- Simple, short English.

## What may be here

- Only my own words, code and drawings. No copied text, PDFs or screenshots.
- No names of clients, employers or teammates, no internal addresses, no keys or passwords. Commit messages too.
- Don't rename or move files without asking. Other pages link to them.

## Git

- Commit and push only when I ask.
- Add files by name. Never use `git add .` or `git add -A`.
- Short, plain commit messages, with no co-author line and no "Generated with" line.
- Use my personal account, never the work one: check `git config user.email` first, and push through the `github-personal` remote.
- Ask me before you force push, rewrite the history or delete something.

## When you talk to me

Simple, short English: what changed, and what I need to decide.

# Working Set (AI)

Agents MUST keep this file updated during a task. Use it to build the Nia query preamble.

## Current objective
- Merge the already-approved `develop` changes into `main`, verify the Vite build, and deploy the public site to Vercel production.

## Repo scope
- repository: Asymmetric-al/web
- in-scope paths (if known):
  - package.json
  - package-lock.json
  - docs/ai/working-set.md
  - docs/ai/stack-registry.md
  - vercel.json
  - .gitignore

## Stack tags (pick from docs/ai/stack-registry.md)
- Vite 6
- React 19
- TypeScript 5.8
- Node.js
- npm

## Known identifiers (exact strings)
- files:
  - package.json
  - package-lock.json
  - docs/ai/working-set.md
  - docs/ai/stack-registry.md
  - vercel.json
  - .gitignore
- symbols:
  - npm run build
  - vite build
  - vercel build --prod
  - vercel deploy --prebuilt --prod
- routes:
  - /
- error strings:
  - N/A

## Expected behavior
- `main` contains the merged `develop` changes, the production build completes successfully, and `https://asymmetric.al` serves the verified Vite app from Vercel production.

## Constraints
- Current branch at task start: `develop`; release branch after sync: `main`.
- `gh pr status` reported PR #6 (`develop`) was already merged.
- Local `main` was fast-forwarded to `origin/main` at merge commit `584e40a`.
- Vercel project `asymmetric-al/web` was created and connected to GitHub repo `https://github.com/Asymmetric-al/web.git`.
- Public alias: `https://asymmetric.al`.
- Current production deployment should be verified with `vercel inspect`, `vercel alias ls --scope asymmetric-al`, and the public URL checks below because deployment IDs change on each `main` push.
- Nia MCP tools are not currently exposed in this session; use direct Git/GitHub CLI and `rg`/file reads as fallback evidence.
- No secrets, tokens, or credentials should be written to repo docs.

## Verification
- `git status --short --branch`
- `gh pr status`
- `git ls-remote --heads origin main develop`
- `npm run build`
- `vercel pull --yes --environment=production --scope asymmetric-al`
- `vercel build --prod --scope asymmetric-al`
- `vercel deploy --prebuilt --prod --yes --scope asymmetric-al`
- `vercel domains add asymmetric.al --scope asymmetric-al`
- `curl -I -L https://asymmetric.al`
- `curl -sL https://asymmetric.al | rg -n "Asymmetric|Philosophy|Missions|Platform|manifest|root" -m 20`
- `curl -I -L https://www.asymmetric.al`

## Nia query preamble (fill before calling Nia)
Repo: Asymmetric-al/web
Branch: main
Goal: Merge the already-approved `develop` changes into `main`, verify the Vite build, and deploy the public site to Vercel production.
Area: release/deployment, package.json, git branches, vercel.json
Stack: Vite 6, React 19, TypeScript 5.8, Node.js, npm
Keywords: develop, main, package.json, package-lock.json, npm run build, vite build, gh pr status, Vercel, deploy, vercel.json, asymmetric.al
Constraints: use repo-scoped evidence; avoid secrets; deploy only after successful build; Vercel project is `asymmetric-al/web`
Evidence required: file paths + symbol names + brief explanation

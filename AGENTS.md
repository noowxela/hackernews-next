# hackernews-next agent notes

Next.js Hacker News reader. Build needs network access to hacker-news.firebaseio.com.

## Verification and guardrails

Before claiming a change is done, prove it with `.cursor/skills/verify-hackernews-next/SKILL.md` (evidence in `/tmp/verify-hackernews-next-evidence/`).

| Rule | Enforced by |
| --- | --- |
| `package.json` and `package-lock.json` stay in sync (history: repeated Next.js security bumps) | `node scripts/check-repo.mjs` (lockSync), run in CI |
| The app builds (includes type check) with live Hacker News data | `npm run build` in `.github/workflows/ci.yml` |
| Never commit `.env*` or keys | `node scripts/check-repo.mjs`, run in CI |
| Both `package-lock.json` and `pnpm-lock.yaml` are committed; update the one for the package manager you used, or both | review only |

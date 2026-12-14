# Omi — Agent Instructions

## Hard rules

These win over everything else in this file. The "Hard rules" check fails a pull request that breaks them.

1. **Never mention Claude or Anthropic** in code, comments, docs, commit messages or pull requests. No `Co-Authored-By` or "Generated with" lines. The only exceptions are tool file names like this one and product features that need the name.
2. **Never put company data in this repository**: company or org names, people, ticket numbers, tenant values, site addresses. Company details live only in the company org repo's Actions variables and secrets. Use made-up examples such as `example.atlassian.net`.
3. **New code:** folders mirror the names in the app's UI, every new file starts with a "Where this appears / What it does" header, and `APP_MAP.md` at the top folder maps screens to folders. Update it whenever folders change.

<!-- Official guidance for writing these files:
     CLAUDE.md: https://docs.anthropic.com/en/docs/claude-code/memory
     AGENTS.md: https://developers.openai.com/codex/guides/agents-md
     Format spec: https://agents.md -->

**Treat `AGENTS.md` as this repository's instruction file.** Every rule for every agent
(Claude Code, Codex, and any other) lives there. This file exists only because some tools
look for `CLAUDE.md` by name — it is the one such pointer in the repo.

- Start with the root [`AGENTS.md`](./AGENTS.md): cross-component rules plus an index.
- When working inside a directory, also read the **nearest `AGENTS.md` at or above it** —
  `backend/`, `app/`, `desktop/macos/`, `.github/`, `web/admin/`, `omi/firmware/`.
  Those carry the detail the root file deliberately omits.
- Add or change rules in the relevant `AGENTS.md`. **Never add instructions here** — this
  file stays a pointer so there is only ever one source of truth to maintain.

@AGENTS.md

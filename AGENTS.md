# dsh-btw

## Fork maintenance

- Type and upstream info: `package.json` `dsh.versioning` (`kind`, `upstreamRepository`, `upstreamVersion`, `upstreamCommit`, `revision`). Keep `repository` pointing to upstream. The version is `<upstreamVersion>+mod.<revision>`.
- Fork modifications: only the `## Fork modifications` section of `README.md`. Do not record them in other files or in other-language READMEs.
- Update that section whenever a modification is added or removed, and on every upstream merge (drop entries upstream now provides; keep unfixed problem fixes).
- After merging upstream, run `node scripts/check-install-safety.mjs` with Node.js 22 and confirm the committed deployable files pass.
- Push rule: pushing branches needs no user approval; pushing tags needs user approval.

## Agent skills

### Issue tracker

Issues are tracked in GitHub Issues for now-actuating/dsh-btw. See `docs/agents/issue-tracker.md`.

### Triage labels

The default five triage labels (needs-triage, needs-info, ready-for-agent, ready-for-human, wontfix). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` and `docs/adr/`. See `docs/agents/domain.md`.

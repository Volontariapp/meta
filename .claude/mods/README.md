# Claude Code Mods for meta

Four mods (Claude Code plugins using function hooks) that complement the shell hooks in `.claude/hooks/`: they expose states that hooks can only block, and automate written conventions.

| Mod | What it does | Source of truth |
| :--- | :--- | :--- |
| `meta-stop-lock` | Status line shown while the STOP lock is active, naming the upstream repositories edited (`npm-packages`, `proto-registry`). Read-only inspection of the marker set by `post-edit.sh` (`<git-common-dir>/volontariapp-stop-guard/<session>`). Never sets or releases the lock. | `AGENTS.md` section 1 |
| `meta-guards` | Prevents adding emojis or em-dashes in `Write`, `Edit`, `git commit`, or `gh pr create/edit/comment`. Only additions are checked: modifying existing lines containing them is not blocked. | `CLAUDE.md` ("No emojis or em-dashes") |
| `meta-repos` | `/repos` command: dashboard showing branch, dirty status, ahead/behind commits for each cloned repo and worktree, along with CI and mergeability for open PRs (READY tag: no conflicts, passing CI). Requires authenticated `gh`. | `repos.json`, `AGENTS.md` section 7 |
| `meta-skills` | Status above the prompt with the number of skills to review and of non-compliant skills (reads `evolve.py status --json`, at most once every 90 s). Command `/skill-search <terms>` to search the project skills. | `.agents/skills/` |

## Activation

The marketplace catalog is `.claude-plugin/marketplace.json` (`volontariapp-meta` marketplace). `.claude/settings.json` declares it (`extraKnownMarketplaces`) and activates all four mods (`enabledPlugins`): after cloning, open `claude` in `meta` and trust the folder.

If Claude Code reports a mod as "not installed", install manually:

```bash
claude plugin marketplace update volontariapp-meta
claude plugin install meta-stop-lock@volontariapp-meta --scope project
claude plugin install meta-guards@volontariapp-meta --scope project
claude plugin install meta-repos@volontariapp-meta --scope project
claude plugin install meta-skills@volontariapp-meta --scope project
```

To disable a mod locally for your personal setup: `claude plugin disable meta-guards@volontariapp-meta --scope local`.

## Developing a mod

The mods API is in early preview: it may evolve across Claude Code releases. Each mod only depends on `claude-code` (types) and separates pure logic (`hooks/<name>.ts`, tested) from runtime registration (`hooks/register.ts[x]`).

```bash
claude plugin validate .claude/mods/<mod>     # manifest + module syntax validation
claude plugin test .claude/mods/<mod>         # tests/*.test.ts
claude --plugin-dir .claude/mods/<mod>        # load mod for a single session
```

Guidelines:

- Functions receiving `$` must be declared at module scope, not inside `register` closure (the validator rejects otherwise). Shared state lives in module-level variables.
- `/skills` is a reserved command name in Claude Code: `$.command.register` will fail and the entire `session.start` hook is skipped. Validate every name with `claude plugin validate`.
- The `tool` matcher accepts an array (`{ tool: ['Write', 'Edit'] }`), not a union variable.
- Tests mock `$` calls using hook handlers named after the operation (`on('fs.read', () => ({ value: ... }))`); a `tool.call` hook mocks the tool.
- No literal emojis or em-dashes in source code: build characters via code (`String.fromCharCode(0x2014)`, `String.fromCodePoint`).

After changing behavior, update the `volontariapp-meta-mods` skill and bump `version` in `plugin.json` (Claude Code only suggests updates when this field increments).

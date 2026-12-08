# Local install and update: atls fork

How the `atls` CLI and skill are installed on this machine, and how to update them. Written for agents. Set the variable first, then run the steps in order and stop at the first failed check.

```
REPO=/home/redzhep/projects/atlassian-skills
```

## Layout

- Checkout: `$REPO`, branch `extend`. That branch is the fork: upstream plus the fork commits listed in the update log. Local `main` mirrors `upstream/main`.
- Remotes: `origin` is the fork on GitHub (`RTrampov/atlassian-skills`). `upstream` is `eunsanMountain/atlassian-skills`.
- CLI: an editable uv tool installed from `$REPO`. The command is `~/.local/bin/atls`. `atls version` reads `__version__` from the checkout, so source edits show up at once. New dependencies or entry points need the reinstall in step 3.
- Skill: the canonical file is `$REPO/src/atlassian_skills/_assets/skills/atls/SKILL.md`. The installed copy is in skillshare's source, `~/.config/skillshare/skills/atls/SKILL.md`. That source is its own git repository. The Claude target `~/.claude/skills/atls` is a symlink to skillshare's `atls` folder, so it follows the source. The Copilot target `~/.copilot/skills/atls` is a copy, refreshed by `skillshare sync`.

## Do not use on this machine

- `atls upgrade` and `atls setup --skills-only` write the skill through the Claude symlink into skillshare's source, and can leave a `SKILL.md.bak` there. They also create `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.copilot/copilot-instructions.md` and a Codex skill. This machine has none of those.
- `atls setup` (the wizard) writes routing blocks into the same files.
- Do not install the PyPI package over this tool. It replaces the fork build with upstream's.
- Do not edit `~/.claude/skills/atls` directly. Edit the canonical file in the checkout, or the skillshare source.

## Update procedure

1. Check the checkout. `git -C "$REPO" status -sb` should show a clean tree on `extend`, at the commit you want to install.
2. Run the checks from the checkout. Stop on any failure.

   ```
   cd "$REPO"
   uv run ruff check src/ tests/
   uv run ruff format --check src/ tests/
   uv run mypy src/
   uv run pytest
   ```

   At `8c4a916` the suite reported 2505 passed, 29 skipped, 1 xfailed.

3. Reinstall the CLI from the checkout.

   ```
   uv tool install --editable "$REPO" --reinstall
   ```

   This installs the current dependencies. On 0.4.3 that adds `truststore` (0.10.4) and pins `cfxmark` to 0.6.1. Without `truststore`, atls quietly falls back to certifi and skips the OS trust store.

4. Check the CLI.

   ```
   atls version                 # must match __version__ in src/atlassian_skills/__init__.py
   uv tool list                 # atlassian-skills <version>
   uv pip list --python "$(uv tool dir)/atlassian-skills/bin/python" | grep -E "^(cfxmark|truststore) "
   ```

5. Update the skill in skillshare.

   ```
   SRC="$REPO/src/atlassian_skills/_assets/skills/atls/SKILL.md"
   cp "$SRC" ~/.config/skillshare/skills/atls/SKILL.md
   cmp "$SRC" ~/.config/skillshare/skills/atls/SKILL.md
   skillshare sync --dry-run    # expect the atls skill to change in the Copilot target only
   skillshare sync
   cmp "$SRC" ~/.copilot/skills/atls/SKILL.md
   ```

   The last `cmp` should print nothing. Skillshare backs up its targets before each sync, under `~/.local/share/skillshare/backups/`.

6. Check the skill and live access. `atls doctor` should list the Claude and Copilot skills at the new version and show no "Update available" banner. These commands are read-only and must exit 0:

   ```
   atls jira user me
   atls confluence user me
   atls bitbucket project list
   ```

7. Add an entry to the update log below and commit it.

## Rollback

- Checkout and CLI: `git -C "$REPO" reset --keep <previous commit>`, then repeat step 3. The fork build before the 0.4.3 update is `74e6d15`.
- Skill: restore the previous `atls/SKILL.md` from skillshare's git history, or from the backup skillshare made before the sync, then run `skillshare sync`.
- Remote branch: pushing `extend` needs GitHub credentials that work in your shell. If the agent session cannot push, ask the user to run the push. Use `--force-with-lease=extend:<expected remote sha>` so the push refuses if someone else has moved the branch. Do not search for or copy credentials to get a push through.

## When upstream has a new release

1. `git -C "$REPO" fetch upstream --tags`
2. List the fork commits on top of the last synced upstream tag. Replace `v0.4.3` with that tag: `git -C "$REPO" log --reverse --oneline v0.4.3..extend`.
3. Build the new port in a worktree outside the checkout: `git worktree add -b extend-sync <path> upstream/<new tag>`, then `git cherry-pick` the fork commits in order.
4. Expect conflicts in `CHANGELOG.md`, `CLAUDE.md`, `README.md`, `SKILL.md`, `pyproject.toml`, `uv.lock`, `src/atlassian_skills/__init__.py`, the Bitbucket client and CLI, `core/client.py`, `core/config.py`, the `_make_client` function in the three CLI modules, and some tests. Resolve them so the fork's behavior survives, and read each fork commit message for its intent.
5. Keep the constraints that upstream's tests enforce:
   - The version stays three-part. `tests/unit/test_docs_contract.py` checks the README roadmap and CLAUDE.md against `pyproject.toml`.
   - Put fork-only changes under `## [Unreleased]` in `CHANGELOG.md`.
   - `SKILL.md` must fit the L2 token budget. `tests/benchmarks/test_l2_schema.py` enforces it.
   - Name every new CLI command or parameter in `tests/fixtures/cli/inventory_delta_classification.json`, or the inventory gate fails.
   - Keep upstream's `uv.lock`. Regenerating it with a different uv changed unrelated markers. Only the root package's version line may need to change.
6. Run the checks, then move `extend` to the port and push with `--force-with-lease` (see Rollback).
7. Run the update procedure above.

## Update log

- 2026-12-08: upstream v0.4.4 (`bfd543e`) plus seven fork commits, `a738f31` through `71b19a1`. Local `main` fast-forwarded to `v0.4.4`. Checks passed (2512 passed, 29 skipped, 1 xfailed). CLI reinstalled from the checkout (`cfxmark 0.6.1`, `truststore 0.10.5`). Skill updated to 0.4.4 in skillshare, Copilot copy synced. `atls doctor` showed v0.4.4 for both skills, and the three read-only live checks exited 0.
- 2026-10-12: upstream v0.4.3 (`4faf3fa`) plus six fork commits, `95d33c2` through `8c4a916`. Pushed to `origin/extend` with a forced update from `74e6d15` (the v0.2.8.1 fork build). CLI reinstalled from the checkout. Skill updated to 0.4.3 in skillshare, Copilot copy synced. `atls doctor` showed v0.4.3 for both skills, and the three read-only live checks exited 0.

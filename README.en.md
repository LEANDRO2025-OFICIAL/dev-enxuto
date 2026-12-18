<div align="center">

# dev-enxuto

**A short coding method for Claude Code: root cause before fixing, test before code, evidence before saying "done".**

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](CHANGELOG.md)
[![Claude Code](https://img.shields.io/badge/Claude%20Code-compatible-orange.svg)](https://code.claude.com/docs/en/skills)
[![No network](https://img.shields.io/badge/network-none-lightgrey.svg)](SECURITY.md)
[![Validar](https://github.com/LEANDRO2025-OFICIAL/dev-enxuto/actions/workflows/validar.yml/badge.svg)](https://github.com/LEANDRO2025-OFICIAL/dev-enxuto/actions/workflows/validar.yml)

[Português](README.md) · [Instalar / Install](#install-in-one-command) · [SKILL.md](skills/dev-enxuto/SKILL.md)

</div>

---

## What it solves

- The agent "fixes" without reproducing the bug and swaps one symptom for another.
- New code without a test that fails first.
- "Done, it works" said without running anything.
- APIs and flags made up because the docs were not checked.
- Diffs with drive-by refactors nobody asked for.

## Before and after

Prompt: "the /orders endpoint breaks for cancelled orders".

**Before**:
> I wrapped the line in a try/catch with a default value. Should work now.

**After** (with the skill):
> Reproduced: `npm test -- orders` fails with `TypeError` at `orders.ts:88`.
> Cause: `findOrder` returns `undefined` for cancelled orders.
> Regression test added; fix applied in `findOrder`.
> CHECK: `npm test -- orders` → 13 passed.

*Illustrative example of format.*

## Install in one command

Pick one option. None downloads anything beyond this repository.

**Option A: Claude Code plugin (marketplace)**

```
/plugin marketplace add LEANDRO2025-OFICIAL/dev-enxuto
/plugin install dev-enxuto@ls-agi-dev-enxuto
```

From the shell: `claude plugin marketplace add LEANDRO2025-OFICIAL/dev-enxuto` and `claude plugin install dev-enxuto@ls-agi-dev-enxuto`. As a plugin the skill is prefixed with the plugin name (`/dev-enxuto:dev-enxuto`), and Claude can also trigger it from the description.

**Option B: script (Linux and macOS)**

```bash
git clone https://github.com/LEANDRO2025-OFICIAL/dev-enxuto.git && cd dev-enxuto && ./install.sh
```

**Option B: script (Windows, PowerShell)**

```powershell
git clone https://github.com/LEANDRO2025-OFICIAL/dev-enxuto.git; cd dev-enxuto; powershell -ExecutionPolicy Bypass -File .\install.ps1
```

The script copies `skills/dev-enxuto` to `~/.claude/skills/dev-enxuto`. It is idempotent (safe to re-run), uses no sudo, no network, and backs up a previous copy that is not its own.

Options: `--dry-run` (preview only), `--dir DIR` (another skills folder), `--uninstall` (uninstalls). Windows: `-DryRun`, `-Dir`, `-Uninstall`.

**Option C: manual install (no script)**

```bash
mkdir -p ~/.claude/skills/dev-enxuto
cp -R skills/dev-enxuto/. ~/.claude/skills/dev-enxuto/
```

Windows (PowerShell): `New-Item -ItemType Directory -Force $HOME\.claude\skills\dev-enxuto; Copy-Item -Recurse -Force skills\dev-enxuto\* $HOME\.claude\skills\dev-enxuto`

To uninstall manually, delete the `~/.claude/skills/dev-enxuto` folder. Restart Claude Code or open a new session to load the skill.

## Step-by-step usage

1. Install (above) and open Claude Code.
2. Check the skill loaded: it should show in Claude Code's skill list.
3. Use one of these commands or prompts:

1. **`fix this bug following dev-enxuto: login returns 500 with an uppercase email`**
   Reproduces, forms a hypothesis, fixes the cause, adds the test and closes with a CHECK line.
2. **`implement CSV export following dev-enxuto`**
   Writes the test first, sees it fail, implements the minimum and proves it passes.
3. **`review this diff following dev-enxuto, sections 7 and 8`**
   Reads the whole diff, runs tests and lint, and looks for secrets, unparameterized SQL, unauthenticated routes and personal data in logs.

4. Read the checklist at the end of the task and, if you like, adapt `SKILL.md` to your workflow (it is a text file).

## FAQ

**Does it require strict TDD every time?**
No. Throwaway prototypes may skip the test as long as the agent says it did. For code touching money, deadlines, legal rules or permissions, the test is mandatory.

**Why "three attempts"?**
After three failed fixes the skill says stop and rethink the design instead of guessing a fourth time.

**Does it work with any language?**
Yes, the method is language-agnostic. The example commands (npm test) are only illustrations.

**Does it replace other method skills?**
It is a shorter alternative. Use it alongside or instead; see the credits.

**How do I turn it off?**
`./install.sh --uninstall`, or tell the agent to ignore the skill in the session.

## Security

- **What it does:** the skill is plain text (`SKILL.md`) that instructs the agent. The installers only copy files from this repository into `~/.claude/skills/`.
- **What it does not do:** no network calls, no telemetry, does not ask for or send secrets, no sudo, installs no packages.
- **Good practice:** read `SKILL.md` and `install.sh` before running. A skill is an instruction to the agent and can carry prompt injection if it comes from an untrusted source.
- Vulnerabilities: see [SECURITY.md](SECURITY.md).

## Credits and licenses

The method condenses well-known practices (systematic debugging, TDD, verification before claiming completion). The three-failed-fixes rule, test-first and "evidence before claims" correspond to concepts in the **Superpowers** project skills (https://github.com/obra/superpowers), MIT license, Copyright (c) 2025 Jesse Vincent. The text here is original wording with no literal copying, but out of courtesy and caution the attribution and MIT license are in [NOTICE.md](NOTICE.md).

Repository license: MIT, Copyright (c) 2026 LS AGI Brasil. See [LICENSE](LICENSE).

## Contributing

Issues and pull requests are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the issue templates. Version history is in [CHANGELOG.md](CHANGELOG.md).

## Like it? Give it a star

If the skill saved you time, a star helps other people find it. Tell us in the issues how you use it.

⭐ **[Star this repo](https://github.com/LEANDRO2025-OFICIAL/dev-enxuto)**

<sub>Maintained by LS AGI Brasil.</sub>

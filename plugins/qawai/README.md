# QAWAI

QAWAI helps you catch hard-to-find bugs before your customers do. It flags double charges, emails that never arrive, filters that lock out legitimate customers over a single word, and failed AI jobs that can push your bill past its daily limit. Each finding points to the code, so you spend less time tracking down the cause.

## Install in Claude Code

```
/plugin marketplace add QAWAI-dev/marketplace
/plugin install qawai@qawai
```

Then, in any repository:

```
/qawai
```

This plugin works in Claude Code. In a claude.ai chat, use the setup command on <https://qawai.dev/account> instead: it adds QAWAI to the AI apps on your computer.

## What it does

`/qawai` starts a QAWAI audit from this assistant. The assistant gives you one line
to paste into a terminal (on a Mac, the Terminal app; on Windows, PowerShell). There you watch the audit
live and answer QAWAI's questions yourself: your agreement to its terms, which audit
you want (what it costs) and which AI model runs it. The audit uses the AI QAWAI can
start on your computer (Claude Code, the Codex command-line tool, an API key you set
up, or a model running on your computer), on your own account and your own tokens. It:

- clones your project into a **sanitized, disposable copy**, leaving known
  secret filenames unopened and locally screening the first 4 KiB of other
  files for high-confidence credential shapes before copying;
- **re-reads every quoted excerpt against the real files** and drops any finding
  that does not reproduce, before the report exists;
- keeps the ledger, the re-audit diff, the count of audits used and the graded
  plain-language report.

The assistant can follow the audit, stop it, and read the report and the fixes
afterwards; it can then fix what was found. A stopped audit continues later at no
new cost.

Your originals are never written to. Your code is never sent to QAWAI.

## What it costs

The Free demo is free (one a day, five in all), with a free account at <https://qawai.dev/account>.
Plans and prices: <https://qawai.dev>

## Where data goes

The audit runs on your computer. It reaches only these places:

- **The AI you choose** (Claude Code, Codex, an API provider or a model on your computer) reads the sanitized copy of
  your project and the audit's instructions, under your own account. QAWAI Cloud is not in this path.
- **api.qawai.dev** (QAWAI Cloud): connecting this computer to your account, starting the Free demo (this computer's
  key and the run id, nothing else), using a paid audit from your plan, and the anonymous scorecard (grade, counts,
  time, tokens and model names; never code, file names or finding text). The scorecard is on by default; turn it off
  with `npx qawai telemetry off`.
- **registry.npmjs.org**: the names and versions of the packages your npm lockfile shows came from npm, to find known
  security holes and updates, and which QAWAI version is the newest. Never file contents. Turn it off with
  `npx qawai packages off`.
- **AI providers you hold keys for**: the list of their models, asked with that provider's own key.
- **Your own deployed site**, only in a Full Audit you start with `--live-site`, and only after you prove you own the
  site: GET requests for its pages and files, with no cookies, logins or forms.
- **Installing**: npm downloads the `qawai` package and its dependencies; one dependency fetches a prebuilt database
  engine from GitHub. The setup command on the account page also downloads Node.js from nodejs.org.

Privacy notice: <https://qawai.dev/privacy.html>. Terms: <https://qawai.dev/terms>. Security reports:
<https://qawai.dev/security>.

## Updates

This plugin pins one QAWAI version. To get a newer one, run `/plugin`, open the **Marketplaces** tab, select `qawai`
and choose **Update marketplace**, or run `claude plugin update qawai@qawai` in your shell. If you installed QAWAI from
Claude's plugin directory, it updates from there instead: install it from one place, not both.

## Requirements

Node.js 22 or newer. The first run fetches the `qawai` package from npm; after
that it is cached.

Help: <https://qawai.dev/help>

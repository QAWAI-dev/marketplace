---
description: Audit this repository with QAWAI — it gives you one line to paste into Terminal, where the audit runs
---

Start a QAWAI audit of this repository.

QAWAI's MCP server is connected. Use its tools; do not try to install or run
anything else, and do not audit from memory. If QAWAI's tools are not available
here, say so and point the user to https://qawai.dev/help.

1. Call `start_audit` with the absolute path of the repository root. It starts
   nothing and spends nothing: it returns one line for the user to paste into a
   terminal (on a Mac, the Terminal app; on Windows, PowerShell). Give the user that line and tell them
   the audit runs there: they watch it and answer QAWAI's questions themselves
   (agreement to its terms, which audit, which model). Never run the line
   yourself and never answer its questions: those answers are theirs.
2. Call `audit_status` when the user asks how it is going, or every 10 minutes
   at most. It reads any audit on this computer, including one running in their
   terminal, and says how far it has got.
3. When it has finished, call `get_report`. Tell the user the grade, what has
   to be fixed before launch, and where the HTML report was written.
   `get_fix_prompts` gives paste-ready fixes: offer to fix the findings.

`stop_audit` asks a running audit to stop. `resume_audit` returns the line
(`qawai resume <run-id>`) to give the user for continuing a stopped audit at no
new cost; do not run it yourself.

If a call says an audit is already running, do not start another one — report
what is running. If anything refuses for licence or plan reasons, relay the
message as-is; it is written for a non-developer and it is accurate.

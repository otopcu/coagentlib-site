---
Modified: 2026-12-13
---

# CoAgentLib

[Visit the documentation](https://otopcu.github.io/coagentlib-site/) · [Read the manuals](docs/manuals/index.md) · [Get help](docs/support.md)

CoAgentLib is a .NET library for building coherence-driven cognitive agents. CoMeta lets you model and inspect their judgments. Start with a [simulated water-sampling decision](https://otopcu.github.io/coagentlib-site/examples/water-sampling/). Change one threshold to see why the same action runs in one case and stays disabled in another.

This repository hosts the documentation site. The editor, agent runtime, software packages and example binaries are distributed separately from these pages.

## Preview the documentation

Use Python 3.12. From the root of this repository, run the following commands in PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m mkdocs serve
```

Open the preview URL printed in the terminal. Stop it with Ctrl+C and check your edits with `.\.venv\Scripts\python.exe -m mkdocs build --strict`.

Read the [disclaimer](docs/disclaimer.md) and [report documentation issues](https://github.com/otopcu/coagentlib-site/issues).

---
Modified: 2026-12-14
---

# CoAgentLib

[Visit the documentation](https://otopcu.github.io/coagentlib-site/) · [Read the manuals](docs/manuals/index.md) · [API reference](https://otopcu.github.io/coagentlib-site/api/) · [Get help](docs/support.md)

CoAgentLib is a .NET library for building coherence-driven cognitive agents. CoMeta lets you model and inspect their judgments. Start with a [simulated water-sampling decision](https://otopcu.github.io/coagentlib-site/examples/water-sampling/). Change one threshold to see why the same action runs in one case and stays disabled in another.

[Try CoMeta Editor online (test version)](https://cometa-editor.onrender.com/). Select **Samples → WaterSampling** and click **Run DeCo**. Use sample data only. See the [editor guide](docs/manuals/cometa-editor.md) for local setup. See the [installation guide](docs/installation.md) for the SDK and editor tool. Install [CoAgentLib 0.0.0.3](https://www.nuget.org/packages/CoAgentLib/0.0.0.3) and the optional [CoMeta Editor tool](https://www.nuget.org/packages/CoAgentLib.CoMeta.Editor/0.0.0.3) from NuGet.org.

This repository hosts the documentation site. The editor and agent runtime run separately.

## Preview the documentation

Use Python 3.12. From the root of this repository, run the following commands in PowerShell.

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m mkdocs serve
```

Open the preview URL printed in the terminal. Stop it with Ctrl+C and check your edits with `.\.venv\Scripts\python.exe -m mkdocs build --strict`.

Read the [disclaimer](docs/disclaimer.md) and [report documentation issues](https://github.com/otopcu/coagentlib-site/issues).

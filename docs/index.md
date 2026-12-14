---
Modified: 2026-12-14
title: CoAgentLib
description: Model how a cognitive agent interprets evidence, chooses a plan and reacts to a change in its model.
hide:
  - navigation
  - toc
---

<div class="ca-hero">
<div class="ca-copy">
<div class="ca-kicker">Cognitive agents &nbsp; / &nbsp; .NET</div>
<h1><img src="assets/coagentlib.svg" width="726" height="128" alt="CoAgentLib"></h1>
<p>Model how an agent interprets evidence and chooses a plan.</p>
<div class="ca-intro"><p>Try the water-sampling model in CoMeta, then follow its decision into a .NET agent. The two thresholds on this page compare recorded runs.</p></div>
<div class="ca-actions">
<p><a href="https://cometa-editor.onrender.com/" class="ca-button" target="_blank" rel="noopener noreferrer">Try CoMeta Editor <span class="ca-test">Test version</span></a>
<a href="installation/" class="ca-text">Install 0.0.0.3</a>
<a href="manuals/" class="ca-text">Read the manuals</a>
<a href="https://github.com/sponsors/otopcu" class="ca-sponsor" target="_blank" rel="noopener noreferrer" title="Support CoAgentLib on GitHub Sponsors" aria-label="Sponsor CoAgentLib on GitHub"><svg viewBox="0 0 24 24" width="18" height="18" aria-hidden="true" focusable="false"><path d="M12 21.35l-1.45-1.32C5.4 15.36 2 12.27 2 8.5 2 5.41 4.42 3 7.5 3c1.74 0 3.41.81 4.5 2.08C13.09 3.81 14.76 3 16.5 3 19.58 3 22 5.41 22 8.5c0 3.77-3.4 6.86-8.55 11.53L12 21.35z"/></svg>Sponsor</a></p>
</div>
</div>

--8<-- "includes/decision.html"

</div>

<div class="ca-section" markdown="1">
<div class="ca-kicker">Getting started</div>

## From model to action

<div class="ca-cards" markdown="1">
<div markdown="1">
<span class="ca-num">01</span>

### Draw the network

In the test editor, choose **Samples → WaterSampling** and select **Run DeCo**. Use sample data only.

[Follow the editor guide →](manuals/cometa-editor.md)
</div>

<div markdown="1">
<span class="ca-num">02</span>

### Compare decisions

Keep the network fixed. Change the threshold and inspect what the agent accepts.

[Compare the runs →](examples/water-sampling.md)
</div>

<div markdown="1">
<span class="ca-num">03</span>

### Run a plan

Bind an action to a plan and check what changed in the simulated environment.

[Use the .NET API →](manuals/coagentlib.md)
</div>
</div>
</div>

<div class="ca-section" markdown="1">
<div class="ca-kicker">Architecture</div>

## Seven kinds of judgment

A patrol agent can use a sensor match as a premise, check whether an observation point is reachable, then choose a plan. If the match remains uncertain, the agent can observe from its current position. Each capability answers a distinct question. The application decides which results to pass on.

<details class="ca-kind"><summary><span>PeCo</span> Perceptual coherence</summary><p><strong>Do a camera detection and a radar track refer to the same vessel?</strong> Associate observations or leave the match unresolved.</p></details>
<details class="ca-kind"><summary><span>CoCo</span> Conceptual coherence</summary><p><strong>Which kinds of vessel fit the observed equipment?</strong> Choose compatible concepts and rule out conflicting labels.</p></details>
<details class="ca-kind"><summary><span>ExCo</span> Explanatory coherence</summary><p><strong>Could a current explain the drop in speed?</strong> Compare competing explanations against the observations.</p></details>
<details class="ca-kind"><summary><span>DdCo</span> Deductive coherence</summary><p><strong>Are all premises for approaching the vessel established?</strong> Check the required premises and trace how a conclusion follows.</p></details>
<details class="ca-kind"><summary><span>AnCo</span> Analogical coherence</summary><p><strong>Can a relay strategy from an earlier mission work here?</strong> Transfer a proposal when the relevant relations match.</p></details>
<details class="ca-kind"><summary><span>EmCo</span> Emotional coherence</summary><p><strong>How should the cost of waiting change a goal’s priority?</strong> Translate an appraisal into a change in priority.</p></details>
<details class="ca-kind"><summary><span>DeCo</span> Deliberative coherence</summary><p><strong>Which available action best supports the current goals?</strong> Evaluate actions against goals, contributions and conflicts.</p></details>
</div>

<div class="ca-bottom" markdown="1">

[Install CoAgentLib 0.0.0.3](installation.md) for .NET 10 or 11. Get the [SDK](https://www.nuget.org/packages/CoAgentLib/0.0.0.3) and [CoMeta Editor](https://www.nuget.org/packages/CoAgentLib.CoMeta.Editor/0.0.0.3) from NuGet.org. [Browse the API reference](api/index.md). [Support](support.md) · [Disclaimer](disclaimer.md)
</div>

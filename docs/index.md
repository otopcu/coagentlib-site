---
Modified: 2026-12-13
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
<div class="ca-intro"><p>Build a decision model in CoMeta, then use it in a .NET agent. Try the two thresholds to see why a survey vessel collects a sample in only one of the recorded runs.</p></div>
<div class="ca-actions">
<p><a href="examples/water-sampling/" class="ca-button">Explore the example →</a>
<a href="manuals/" class="ca-text">Read the manuals</a></p>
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

Represent a priority, a goal and an action. See how they connect in CoMeta.

[Model in CoMeta →](manuals/cometa-editor.md)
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

CoAgentLib uses C# and .NET 11. CoMeta is a local, browser-based editor for `.cometa` models. This site contains the documentation and a simulation example. [Support](support.md) · [Disclaimer](disclaimer.md)
</div>

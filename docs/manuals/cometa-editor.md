---
Modified: 2026-12-14
---

# CoMeta Editor User Guide

Open a model, change one input and check the resulting decision. The [Programmer’s Manual](coagentlib.md) shows how the same document runs in .NET. Select any screenshot to view it at full size.

## Try the online test version

[Try CoMeta Editor](https://cometa-editor.onrender.com/){.ca-button target="_blank" rel="noopener noreferrer"}

1. Choose **Samples → WaterSampling** and select **Run DeCo**.
2. Inspect **Collect water sample**, then [compare the two thresholds](#compare-two-thresholds).
3. Use **Save .cometa** to download your model before leaving the page.

The hosted editor is a test version. Use built-in samples or non-sensitive test data. For private models, [run the editor locally](#run-from-powershell). With a local SDK ZIP, [install the separate editor tool](../installation.md#run-cometa-editor).

| To try this | Start here |
| --- | --- |
| Make a first decision | [Water sampling](#author-a-usv-water-sampling-model) · [Run DeCo](#run-deco) · [Joint support](#model-joint-support) |
| Explain a change in evidence | [ExCo](#model-and-run-exco) · [DdCo](#model-and-run-ddco) · [PeCo and patrol replay](#model-and-run-peco) |
| Compare competing plans | [AnCo](#compare-plan-selection-with-anco) · [CoCo](#compare-plan-selection-with-coco) · [EmCo](#compare-plan-selection-with-emco) |
| Connect the models | [Decision context](#inspect-the-coupled-usv-models) · [Change a mission](#change-a-running-usv-mission) · [Revise two models](#edit-two-reasoning-models-during-a-mission) |
| Prepare a figure or a local copy | [Export](#export-a-diagram-for-publication) · [Local deployment](#publish-for-local-use) |

## Run from PowerShell

For a local installation, use the .NET 11 SDK and a CoherenceFramework source checkout. The ASP.NET Core application opens in a browser at [http://127.0.0.1:5178](http://127.0.0.1:5178). If you have the test version open, skip to [the first model](#open-the-model).

From the solution root, run the editor project. Press **Ctrl+C** in the terminal to stop it.

```powershell
dotnet run --project src/CoMeta/Editor/CoMeta.Editor.csproj
```

If the stable SDK is installed in the repository, you can invoke it directly from the solution root.

```powershell
.\.dotnet\dotnet.exe run --project src/CoMeta/Editor/CoMeta.Editor.csproj
```

## Author a USV water-sampling model

### Open the model

Choose **WaterSampling** from **Samples** at the top left. The left panel contains the file and drawing tools, the center shows the network and the right panel shows the properties of the current selection. Click the canvas to return to the network controls. **Fit** brings all units into view.

Click **Run DeCo**. Follow the link from the special unit to the goal and the support from the action. Read the action's activation independently of the goal's activation.

[![CoMeta shows the sampling goal, the action accepted at 0.2874 and the threshold of 0.1](images/cometa-water-sampling.png)](images/cometa-water-sampling.png)

*The water-sampling action passes the threshold. The application still has to run the corresponding plan.*

### Build the network

To recreate the `WaterSampling.cometa` example, save any work you want to keep before starting a new document.

1. Start with **New DeCo**. Add a **Goal** named `Measure water quality`, an **Action** named `Collect water sample`, and a **Special** unit named `Sampling priority`. Apply each name in **Properties**. The local USV example binds its plan to the unique Action named `Collect water sample`.
2. Set the special unit's **Activation** to `1` and apply the edit. Use **Connect units** to add a **GoalExcitation** link from `Sampling priority` to `Measure water quality`. Add an **Excitatory** link from `Collect water sample` to `Measure water quality`, then set its **Degree** to `1` and apply the edit.
3. Set **DeCo acceptance threshold** to `0.1` and leave the field to apply the change. Click **Run DeCo** and confirm that `Collect water sample` shows **Accepted** with activation about `0.2874`.
4. Select **Save .cometa**. Run the following command from the repository root with the bundled model, or pass the path of the `.cometa` file you saved.

```powershell
dotnet run --project Samples/UsvAgent/UsvAgent.Sample.csproj -c Release -- --model Docs/Samples/DeCo/WaterSampling.cometa
```

### Compare two thresholds

The console reports `Simulated water sample collected: True.` To exercise a rejected decision, set the threshold to `0.9` in CoMeta, save the edited model, and pass the new file to the same command. The sample reports `False` and exits with code `1`. [Recorded outcomes](../examples/water-sampling.md#read-the-results)

[![The same sampling action is rejected at a threshold of 0.9 with activation unchanged](images/cometa-rejected.png)](images/cometa-rejected.png)

*The threshold changes acceptance. It leaves the activation at 0.2874. Save each version under its own name to compare both in the [C# example](coagentlib.md#execute-an-enabled-plan).*

## Open and Edit a Network

1. Under **New**, select **DeCo**, **ExCo**, **DdCo**, **PeCo**, **AnCo**, **CoCo** or **EmCo** to start an empty network. You can also choose **Samples** or upload a `.cometa` file under **Open a network**. The document restores the network type and layout together.
2. To open an older `.decom`, `.nene`, or network `.xmi`, select it under **Model file**. To recover its saved drawing, also select the matching `.diagram` or `.layout.xmi` under **Companion layout**. A standalone model can still run DeCo. The editor arranges its nodes when no layout is provided.
3. Add units from **Diagram tools**. To add a link, choose its kind, click **Connect units**, then select the source and target.
4. Drag units to reposition them. Use **Fit** and the zoom buttons to adjust the view. Edit names, activation, link degree, and link weight in **Properties**.
5. Click **Save .cometa** to download a single document. Open that document later to restore the model, node positions and sizes, and connection routes. To convert older files, open them as described in step 2 and save a `.cometa` document.

The editor imports positions, sizes, and route coordinates from a legacy diagram. Its own styles are used for shapes and connection crossings. Uploaded source files remain intact.

The source tree includes DeCo, ExCo, DdCo, PeCo, AnCo, CoCo and EmCo samples as `.cometa` documents.

## Run DeCo

1. Open a network containing goals or actions. If you edited a field in **Properties**, click **Apply changes** first.
2. Set **DeCo acceptance threshold** in the right panel and leave the field to apply the edit. Leave it blank to use the default of `0`. A goal or action is accepted when its final activation is at least the threshold. The value is saved with the model.
3. Click **Run DeCo** in the diagram toolbar. The DeCo runtime evaluates the open network, including applied changes that you have yet to save.
4. Read **Accepted** or **Rejected** and the final activation on each goal and action. The diagram rounds values to four decimal places. To see the full value, select the node or hover over it. Special units can supply goal priorities, and only goals and actions receive decision labels.
5. Use **DeCo results** to see the totals or clear the annotations. Editing the network clears the result. Moving a node or editing a link route keeps the result visible. Click **Run DeCo** again after changing the network.

Decision annotations are held in the browser. A `.cometa` document contains the authored network and its layout. Run DeCo again after reopening it to restore the annotations.

### Example with ColReg

[![CoMeta Editor showing two accepted and two rejected DeCo decisions on the ColReg network](images/cometa-run-deco.png)](images/cometa-run-deco.png)

To reproduce the screenshot, choose **ColReg** from **Samples** or open its `.cometa` document, then click **Run DeCo**. Read the result on each goal and action.

| Unit | Type | Decision | Final activation shown |
|---|---|---|---:|
| Traverse | Goal | Accepted | `0.6513` |
| Move | Action | Accepted | `0.0973` |
| Safety | Goal | Rejected | `-0.5327` |
| Communicate | Action | Rejected | `-0.2830` |

Green outlines mark accepted units and red outlines mark rejected units. The black rings are special units that supply goal priorities. Pale pink marks goals, pale cyan marks actions, and dotted red lines show inhibitory links. The **DeCo results** panel totals the four evaluated units. **Clear results** removes the annotations from the diagram.

## Model Joint Support

Select one goal and at least two actions with **Ctrl+click**, then click **Create group** under **Shared support**. DeCo treats those actions as jointly supporting the goal. Each action also supports the other actions. The group contributes a weight of `0.04 / number of actions` in each direction of each connected pair.

Purple dashed links connect the goal to each member action and connect each pair of actions in the group. A label such as **S1 +0.02** gives group S1's contribution in each direction. If groups share a pair, the link lists each contribution on a separate line. Group labels match the entries in **Support groups**.

Choose **All groups** to show every contribution or choose one group to show its links. SVG and PNG exports include the groups shown on the diagram. With a group chosen, you can select its members, update it from the current selection, or remove it. Deleting a member removes the group. These edits support Undo and Redo. Copy the goal and every member together to include the group in a paste. Save the network as `.cometa` to retain the groups.

**Try it on ColReg.** Open a fresh copy. Select **Safety**, then hold **Ctrl** and select **Communicate** and **Move**. Click **Create group**. With two members, each of the three pairs gains `0.04 / 2 = 0.02` in each direction. The labels report the group's contribution separately from any ordinary link. Run DeCo again to recompute the combined effect.

[![S1 contributes 0.02 between Safety and both actions and between Communicate and Move](images/cometa-joint-support.png)](images/cometa-joint-support.png)

## Model and Run ExCo

Choose **New ExCo** to author an explanatory coherence network, or open **USV-ExCo** from **Samples**. Add **Hypothesis** and **Observation** units. Draw an **Explanation** from the explaining proposition to the proposition it explains. Use a **Conflict** link for competing explanations.

Select an observation and enter an **Evidence strength** from `0` to `1`, or leave it blank until you have a measurement. Click **Apply changes**, then **Run ExCo** to see final activations on the diagram. Save as `.cometa` to keep the network type, evidence inputs, and layout. The USV case study's DeCo model opens separately from the same Samples menu.

[![The USV ExCo model shows competing explanations for a speed loss](images/cometa-run-exco.png)](images/cometa-run-exco.png)

*With speed loss as the common observation, compare the two hypotheses. Then enter a flow measurement and rerun the model.*

## Model and Run DdCo

1. Choose **New DdCo**, or open **Docking-Distance-Validation** from **Samples**. Add a **Proposition** for each statement and a **Deduction** for each set of premises that jointly entail a conclusion.
2. Use **Premise** links from each premise proposition to the deduction. Use one **Conclusion** link from that deduction to the conclusion proposition. Use a separate deduction for each alternative set of premises that entails the same conclusion.
3. Link opposing propositions with **Contradiction**. When a proposition has independent support or opposition, select it and enter a value from `−1` to `1` under **Independent support**. Leave it blank for zero input. Click **Apply changes**.
4. Click **Run DdCo** to see activations and acceptance on the propositions. A proposition is accepted when its activation exceeds the **DdCo acceptance threshold**. The default is `0`. Save as `.cometa` to keep the model, input strengths, threshold, and layout. Run DdCo again after reopening to refresh the annotations.

Acceptance reflects the proposition's coherence with the network and its inputs. To establish a logical conclusion or satisfy a mandatory precondition, check the required premises separately. [DdCo in C#](programming/reasoning.md#inspect-perception-explanation-and-deduction)

[![The docking network connects two premises to a deduction and shows the conflicting distance claims](images/cometa-run-ddco.png)](images/cometa-run-ddco.png)

*Select the deduction to trace the two inputs and its conclusion. [Check mandatory premises in C#](programming/deliberation.md#check-mandatory-premises) before using a conclusion to enable an operation.*

## Model and Run PeCo

1. Select **AmbiguousCamera** from **Samples** and click **Run PeCo**. The radar reference and both camera candidates are already in the sample. Each candidate reaches activation `0.2964`, and the diagram toolbar reports **Ambiguous · no unique match**.
2. Select a candidate to inspect its position and velocity differences from the reference. To edit a measurement, update the **Position X/Y** or **Velocity X/Y** fields and click **Apply changes**. Diagram dragging changes the layout.
3. Under **Association thresholds**, set the maximum position and velocity differences and the **Minimum activation difference**, then click **Apply thresholds**. Candidates outside either cue bound show **Outside cue bounds**. The minimum activation difference is the lead the top candidate needs over the runner-up. Documents that omit it use `0.15`.
4. To obtain a unique match, set **Camera candidate 1**'s **Velocity X** to `0.5` and the maximum velocity difference to `0.25`. Leave the maximum position difference at `5`. Run PeCo again. The first candidate is outside the velocity bound, and the second matches at `0.4665`.
5. Click **Save .cometa** to keep the thresholds, track measurements, and layout. Open that document and click **Run PeCo** to recalculate the result.

[![CoMeta Editor showing two equal PeCo activations and an ambiguous camera association](images/cometa-run-peco.png)](images/cometa-run-peco.png)

Choose **New PeCo** for a new model. Add one **Reference track** and the **Candidate track** units to evaluate. PeCo derives the support and competition constraints from the measurements and bounds. [PeCo in C#](programming/reasoning.md#inspect-perception-explanation-and-deduction)

### Compare the USV patrol with edited PeCo thresholds

1. Open **Samples → AmbiguousCamera**. Set **Maximum position difference** to `0.5`, leave **Maximum velocity difference** at `0.75`, and click **Apply thresholds**.
2. Click **Run USV patrol**. CoMeta runs the same simulation twice with the sample thresholds and the open model thresholds. The Simulation World supplies the track measurements for both runs.
3. At **2 s**, the sample thresholds allow camera candidate 2 to match. The World Model records the camera evidence, the movement preconditions are **Applicable**, and DeCo selects **Move to observation point**. With the narrower position bound, PeCo finds no match, movement remains **Undetermined**, and the earlier **Observe here and report** selection stands. ExCo's possible-distress assessment remains `0.5976` in both runs.
4. Use **Simulation frame** to inspect the initial ambiguity at **1 s** and subsequent observations. The DeCo section shows when the agent last made a decision. Candidate activations come from that decision.

[![USV patrol replay comparing World Model evidence, movement applicability, and the selected DeCo task](images/cometa-usv-patrol-replay.png)](images/cometa-usv-patrol-replay.png)

To compare activation differences, set the maximum position difference to `5` and the maximum velocity difference to `20`. Run the patrol with **Minimum activation difference** at `0.15`, then apply `0.04` and run it again. Compare the **Open model thresholds** column at **2 s**. Both runs score the candidates at `0.2687` and `0.3161`. At `0.15` the association is **Ambiguous** and **Observe here and report** remains the latest selection. At `0.04` camera candidate 2 matches, the World Model's precondition check marks movement **Applicable**, and DeCo selects **Move to observation point**. [C# replay](programming/deliberation.md#trace-a-percept-to-a-plan)

## Model and run AnCo

1. Choose **AnCo-RelayTransfer** from **Samples**. The left side represents an earlier case. A radio relayed tide and wind readings to an office. The right side represents the current situation. Two water sensors send reports through the east relay to a vessel.
2. Click **Run AnCo**. The diagram pairs the radio with the east relay. The two sensor roles can exchange places, so the two complete mappings yield one proposal. The inspector lists the bindings, the proposed relay outage and the plan to switch to a backup. An agent can assess the proposal with current evidence before choosing an action.
3. Select the **feeds** link on the right. Change **Predicate** to `monitors`, apply the edit and run again. No complete mapping remains. Undo the edit. Changing **Comparison purpose** to a value different from the focus role's **Case purpose** also prevents transfer.

[![AnCo matching two earlier sensor roles to new sensors and proposing one response](images/cometa-run-anco.png)](images/cometa-run-anco.png)

To build a network, choose **New AnCo**. Add **Case role** units and one **Focus role** per prior case. Give the roles in each case the same **Prior case ID**. On its focus, set **Case purpose**, **Proposed explanation** and **Proposed plan**. Add **Entity** units for the new situation. Draw directed **Relation** links within each case and separately between entities. Edit each predicate. The runner matches these relations and their directions. It can match differently named roles and entities. No links between the two sides are needed.

## Compare plan selection with AnCo

Open **Samples → AnCo-RelayTransfer** and click **AnCo → ExCo → DeCo**. The editor runs two agents with the same missing reports, failed test and service notice. One agent has no prior case. The other can use the open AnCo model, including applied edits.

1. Keep **Failed test at** set to **East relay** and leave **Scheduled service notice** unchecked. The two sensor mappings agree on one proposal. The agent adds `relay-outage-east` to ExCo and `switch-to-backup-east` to DeCo.
2. In **ExCo**, the failed test supports the mapped outage (0.5529). The agent adopts it and raises the goal priority for switching to 1.00.
3. In **DeCo**, the agent without the case selects `request-status` from two candidates. With the case, switching wins among three candidates (0.4676 versus 0.3315 for requesting status). Compare activations within each column. Adding a competing action also changes the scores of the original actions.
4. Click **Show on diagram** to see the role mappings and the target of the transferred plan. **AnCo results** lists the adopted explanation and both orders. **Run AnCo** returns to the mapping view.

[![Two agents compare ExCo hypotheses and DeCo candidates after an east relay test fails](images/cometa-anco-exco-deco.png)](images/cometa-anco-exco-deco.png)

[![The AnCo diagram identifies the east relay and the inspector compares the two selected orders](images/cometa-anco-exco-deco-diagram.png)](images/cometa-anco-exco-deco-diagram.png)

### Separate a proposed plan from a selected plan

| Change in the open example | What to check |
| --- | --- |
| Choose **No failed test** | The backup plan is available with goal priority 0. Both agents request status. |
| Keep **No failed test** and check **Scheduled service notice** | Both agents adopt scheduled service and wait for reporting to resume. |
| Uncheck the notice and choose **Vessel** | A failed test on another entity gives the east relay hypothesis no support. |
| Restore **East relay**. Change the current **feeds** predicate to `monitors` and compare again. | The analogy breaks. Both agents retain the original two candidates. |

For your own `.cometa` model, open an AnCo network and select the entity whose test failed. Uploaded documents start with **No failed test**. The comparison uses the USV missing-report policy. It builds the ExCo and DeCo networks for each trial and records the selected order in memory. The diagnostic controls and results stay outside the saved model. [C# example](programming/reasoning.md#transfer-a-case-and-classify-a-contact)

## Model and run CoCo

1. Open **CoCo-SurveyCraft** and click **Run CoCo**. Hull and survey array are observed. Their direct support is 0.80 for Vessel and 0.35 for Survey craft. With a threshold of 0.50 and a 0.30 association, the best compatible set contains both concepts and scores 0.45.
2. Select **Survey array** and change **Observation** to **Not observed**. Apply and run. Only Vessel remains accepted.
3. Also mark **Mooring** as **Observed**. Vessel and Buoy now have equal support, and the red exclusion link prevents accepting both. Each is **Undetermined**. Click a concept to inspect its direct support.

[![CoCo displaying observed attributes, concept links and the best compatible set](images/cometa-run-coco.png)](images/cometa-run-coco.png)

For a new network, choose **New CoCo** and add **Attribute** and **Concept** units for a single entity. Connect an attribute to a concept with **Attribute support**. Connect two concepts with **Association** for a signed contribution or **Exclusion** for a forbidden pair. Weights range from −1 to 1. Enter each pair once. The threshold is a cost per concept. An association alone cannot supply an unobserved attribute. Start with a small model because the runner compares compatible subsets.

## Compare plan selection with CoCo

Open a fresh **CoCo-SurveyCraft** sample and click **PeCo → CoCo → ExCo → DeCo**. The comparison runs automatically. Both agents use the same camera returns, radar track, behavior observations and four plans. One agent checks each concept against direct evidence. The other uses CoCo to choose compatible concepts jointly.

1. Keep **Distinct velocities** and **Repeated stops**. PeCo selects the second camera return. It supplies **Hull** and **Survey array**.
2. Under **Accepted concepts**, the direct check accepts **Vessel**. The array contributes 0.35 toward **Survey craft**, below the 0.50 threshold. The association with **Vessel** adds 0.30 to the joint score. CoCo accepts both concepts.
3. In **ExCo**, only the second agent can propose `sampling-run`. The later stops support that explanation. In **DeCo**, its goal priority rises to 1.00. The agent selects `monitor-sampling` (0.5564) over `observe-again` (0.5143). Compare plan activations within each column.
4. Click **Show on diagram**. The **Survey craft** badge shows **No → Yes**. Select a concept to see its direct support. The inspector lists both explanations and orders. **Run CoCo** returns to the standalone classification.

[![The same contact leads to another observation without CoCo and monitoring with CoCo](images/cometa-coco-plans.png)](images/cometa-coco-plans.png)

### Change one input at a time

| Change from the fresh sample | Expected result |
| --- | --- |
| Select **Steady passage** | CoCo still proposes sampling. ExCo favors ordinary transit. Both agents continue patrol. |
| Select **No observation** | Neither agent adopts an explanation. Both observe again. |
| Select **Identical candidates** or **Both outside bounds** | PeCo cannot select a unique contact. The comparison withholds its attributes and behavior. |
| Set the association weight to `0` and apply the edit | Survey craft loses joint support. Both agents observe again. |
| Mark **Transects** as observed alongside the array | Direct survey support reaches 0.70. Both agents monitor sampling when stops are observed. |

[![The contact diagram shows how classification changes and the inspector lists both plans](images/cometa-coco-diagram.png)](images/cometa-coco-diagram.png)

For an uploaded CoCo model, expand **Concept roles for this comparison**. Select three distinct concepts to represent vessel, survey craft and buoy. Uploaded files start with **No observation**. Choose a later behavior to evaluate the generated explanations. The controls are temporary. Saving a model preserves the authored graph. The USV simulation records each selected order in memory.

Repeated stops can also occur during transit. The contact study includes a case where these same inputs produce the wrong order. [C# example](programming/reasoning.md#transfer-a-case-and-classify-a-contact)

## Model and run EmCo

1. Open **EmCo-PatrolAppraisal** and click **Run EmCo**. The initial valence of waiting is −1 and its acceptance is 1. The link produces a delay appraisal of −0.8. With baseline 0.45 and priority influence −0.75, the priority preview for `clarify-distress` reaches 1.00.
2. Select **Waiting for a reply**, set **Acceptance** to `0`, apply the edit and run again. The source contributes nothing and the preview returns to 0.45.
3. Select **Delay** to edit its goal ID, baseline and signed influence. **V** denotes final valence and **P** denotes the adjusted goal priority. The preview leaves the separate DeCo document unchanged.

[![EmCo displaying the delay appraisal and the resulting priority for the clarification goal](images/cometa-run-emco.png)](images/cometa-run-emco.png)

Choose **New EmCo** to start with a blank model. Add **Affect** units and an **Appraisal** for each goal to preview. Draw **Influence** links from each source to its target. Valence, link weight and priority influence range from −1 to 1. Acceptance and baseline priority range from 0 to 1. Each appraisal requires a distinct goal ID.

Use **Save .cometa** to keep the authored inputs and diagram layout for any of these networks. Run the reopened document to recalculate its results. [Runtime APIs](programming/reasoning.md)

## Compare plan selection with EmCo

1. Open **Samples → Patrol-DeCo** and click **EmCo → DeCo**. The editor pairs the open network with **EmCo-PatrolAppraisal**. The comparison runs automatically.
2. Keep **Patrol · coverage 1.00**. Drift is observed, coverage is due and movement eligibility is undetermined. Both runs exclude **Move to observation point**. Without EmCo the clarification priority is 0.45. With EmCo the delay appraisal is −0.8 and the priority is `clamp(0.45 + (−0.75 × −0.8), 0, 1) = 1.00`.
3. Read the two selections and the activations below. Both actions meet the 0.05 threshold. **Continue patrol** leads initially (0.3459 versus 0.3199). After the adjustment **Observe here and report** leads (0.3880 versus 0.3110). The highest accepted action wins. Exact ties use ascending action ID. If no action qualifies, the editor reports no selection.
4. Click **Show on diagram**. The goal shows the change in priority, the chosen action is marked **Selected**, and excluded actions have a dashed outline. Click a unit to inspect its activation in both runs. The black special units retain the authored values. **Run DeCo** returns to the ordinary solver view.

[![CoMeta comparing the two selected plans, the goal priority and both action scores](images/cometa-emco-deco.png)](images/cometa-emco-deco.png)

[![DeCo diagram showing the effective clarification priority, selected observation plan and excluded movement](images/cometa-emco-deco-diagram.png)](images/cometa-emco-deco-diagram.png)

### Check why a plan stays the same

- Choose **Patrol · coverage 0.80**. Observation already leads without EmCo. Its activation increases and the winner stays the same.
- Choose **As authored**. The sample DeCo file already assigns 1.00 to clarification and 0.25 to coverage. All three actions are available. Both runs choose **Move to observation point**.
- To edit the appraisal, open **Samples → EmCo-PatrolAppraisal**. Select **Waiting for a reply**, set **Acceptance** to `0` and click **Apply changes**. Click **EmCo → DeCo** and choose **Patrol · coverage 1.00**. Both runs now use 0.45 and select **Continue patrol**.

### Connect your own models

Select a DeCo goal and copy **Goal ID** from **Properties**. Enter that exact ID in the EmCo appraisal's **DeCo goal ID** field. Each appraisal must identify one distinct DeCo goal. Renaming a goal leaves its ID unchanged. An unknown ID, an action ID or a duplicate mapping prevents comparison.

Open either model, click **EmCo → DeCo** and use **Choose EmCo file** or **Choose DeCo file** for the other `.cometa` document. The open model includes edits you have applied. The companion comes from the selected file. **Use sample** restores the bundled companion. A newly uploaded pair starts with **As authored**.

With DeCo open, **Decision context** in the comparison uses the facts and rules from the [decision context editor](#edit-and-preview-decision-context). Both runs use the same task effects and availability. EmCo supplies the final priority for each mapped goal, using the baseline and influence in its appraisal. Other priorities keep their DeCo values. Click **Compare plans** to recalculate.

The preview selects a plan without executing it. Saving keeps the model and its layout. The companion selection and computed priorities last only for the current workspace. [C# comparison](programming/reasoning.md#compare-the-same-decision-with-and-without-emco)

## Inspect the Coupled USV Models

1. Open **USV-DeCo** from **Samples**, click **Decision context**, and choose **Load USV integration**. The view references `USV-ExCo.cometa` and loads the sample priority rules, task effects, and preview contexts.
2. Click **Preview decision** with **Before diagnosis** selected. `Clarify slowdown` has priority `1`, and drift compensation uses the authored degree `1`.
3. Choose **Opposing current** and preview again. The results show the change from the previous preview. The clarification priority falls to `0` and the drift compensation degree rises to `3`. **Propulsion fault** gives drift compensation degree `0` and safe holding degree `2`.
4. Open **USV-ExCo** from **Samples** to inspect the explanation graph. Use **Run ExCo** to evaluate its evidence inputs. Run the USV case study for the full loop from sensors and hypothesis assessment to plan execution and feedback.

Set both **Opposing flow measured** and **Abnormal motor response** to evidence strength `1` with the initial speed-loss evidence in place. **Run ExCo** shows both hypotheses at `0.2883`. The console comparison shows how the coupled agent and the DeCo-only agent respond to these measurements and to missing sensor channels.

```powershell
dotnet run --project CaseStudies/Usv.ExcoDeco/Usv.ExcoDeco.CaseStudy.csproj -- --compare current --trace
```

[![The opposing current preview shows the observation values, matched rule and task contributions](images/cometa-context.png)](images/cometa-context.png)

## Edit and Preview Decision Context

1. Open a DeCo `.cometa` document. Select a goal or an excitatory action-to-goal link on the diagram, then click **Decision context**. You can also choose the target from **Goal or task support link** in the view.
2. Under **World Model**, reference an ExCo `.cometa` document to import observation IDs and hypothesis IDs. Hypothesis IDs are available as belief references. Use **Add proposition** for other World Model facts, such as the `thrust-available` observation. Identify each fact by its source and stable proposition ID.
3. Add a priority rule or a task effect rule. A priority rule has a value for a match and an **Otherwise** value. A task effect has a description, a contribution, and a set of conditions that must all match. Use distinct conditions for alternative effects on the same link. The authored link degree applies when every effect is unmatched.
4. Set each fact for the preview to **True**, **False**, or **Unknown**. Unknown represents an absent record. Click **Preview decision** to see the effective priorities and degrees, the conditions that determined them, and the accepted and rejected units with their activations. The editor builds a preview snapshot from your inputs. In a running agent, observations and the belief acceptance policy supply that snapshot.
5. Expand **Rule files** to open or download the priority and task effect JSON arrays. Keep these alongside the DeCo `.cometa` document and load them through the DeCo API. **Save .cometa** saves the network and layout. While the workspace stays open, you can close and reopen **Decision context** to continue editing its rules. [C# example](programming/deliberation.md#deliberate-with-world-model-context)

## Change a running USV mission

Run the simulator from the source root and leave it open alongside CoMeta.

```powershell
dotnet run --project CaseStudies/Usv.Experiments -c Release -- --live-deco CaseStudies/Usv.Experiments/RuntimeChange/patrol.cometa
```

Start the live USV session and issue `step 111`. The three digits make patrol, sampling and the probe available. The initial mission selects patrol.

1. Open **Samples → Runtime-patrol**. Select **Patrol sector** and **Take sample** in turn. In **Properties**, their **Registered plan ID (optional)** values are `patrol` and `sample`. The field stores the key in the agent's plan registry. Names can change independently.
2. Add a **Goal** named **Investigate pollution** and a **Special** unit with activation `0.95`. Connect the special unit to the goal with **GoalExcitation**.
3. Add an **Action** named **Measure turbidity**. Set **Registered plan ID (optional)** to `inspect` and click **Apply changes**. Connect the action to **Investigate pollution** with **Excitatory** and degree `1`. **Runtime-investigate** shows this version.
4. Click **Save .cometa**. In the running simulator type `load` followed by a space and the saved path, then `step 111`. Check for `inspect` and a recorded reading. The simulator loads the file on command and does not watch the download directory.
5. Connect the original **Take sample** action to **Investigate pollution** with another **Excitatory** link. Set its degree to `0.65`. This is independent support by one action. **Runtime-shared** shows this version. Save and load it, then try `step 111` and `step 110`. Both select `sample`.
6. Set the last degree to `0.40`, save and load again. The same steps now select `inspect` and `sample`. Reload the initial document to restore patrol at `111`.

A blank plan field falls back to the action ID. An ordinary editor evaluation does not require an execution binding. The [runtime host](programming/revision.md#bind-a-new-mission) checks that every key resolves before it accepts a document. A new physical operation still needs an implementation.

[![The Runtime-investigate mission binds Measure turbidity to the registered plan inspect](images/cometa-runtime.png)](images/cometa-runtime.png)

## Edit two reasoning models during a mission

```powershell
dotnet run --project CaseStudies/Usv.Experiments -c Release -- --live-reasoning CaseStudies/Usv.Experiments/ModelRevision 11011
```

Start the fixed-record USV session and enter `step`. Keep the console open. All six documents below appear under **Samples**. The original **Mission-DeCo** has a goal with ID `investigate`. The simulator already knows how to execute its three plans.

1. Open **Water-ExCo**. Add a **Hypothesis** named **Runoff**. In **Properties**, set **DeCo goal ID if adopted (optional)** to `investigate` and click **Apply changes**.
2. Connect **Runoff** to **High turbidity** and **Conductivity anomaly** with two **Explanation** links. Connect **Runoff** to **Suspended sediment** and **Sensor drift** with two **Conflict** links. **Runoff-ExCo** shows the result.
3. Click **Save .cometa**. In the simulator enter `ex` followed by the saved file path, then `step`. The new hypothesis leads. The station proof is still missing and the vessel continues patrolling.
4. Open **Station-DdCo**. Add one **Deduction** named **Two source check**. Draw **Premise** links from **Shore fix** and **Marker matches** to the same deduction. Draw its **Conclusion** link to **Station confirmed**. Leave the original tag deduction intact. **Survey-DdCo** shows the result.
5. Save and enter `dd` followed by the saved path, then `step`. Check that both grounds appear and that a bottle is collected. Enter `ex Water-ExCo.cometa` and `step` to see patrol resume while the station remains confirmed.
6. **Probe-DeCo** is a separate follow-up model. Its measurement link uses degree 0.85 instead of 0.70. Load it with `deco Probe-DeCo.cometa` in a fresh session to reproduce the alternative ranking.

The editor evaluates the active document in isolation. The running USV combines the documents when you load them. Changing a display name leaves the bound ID intact. If the simulator rejects a binding, the preceding revision remains installed.

[Compare the same revisions through the API](programming/revision.md#revise-two-reasoning-models).

## Edit a Link Route

1. Select a link on the diagram. The editor shows circular handles at its bends and a **+** on each segment with room for another handle.
2. Click a **+** to insert a bend on that segment. Drag a bend handle to reposition it.
3. Select a bend and click **Remove selected bend** in **Link route**, or press **Delete** while a bend handle has focus. With the keyboard, press **Enter** on a link to show its handles and on a **+** to insert a bend.
4. Click **Save .cometa**. Reopen the downloaded document to restore the edited route.

## Undo and Redo

Use **Ctrl+Z** to undo the last diagram edit and **Ctrl+Y** to redo it. The diagram toolbar also has **Undo** and **Redo** buttons. This works for adding or deleting units and links, moving units, and inserting, moving, or removing bends. Deleting a unit and its connected links is one step.

A new edit after undo replaces the available redo steps. **Save .cometa** saves the current state of the diagram, and opening a document starts a fresh history. Text fields use the browser’s own undo and redo until you click **Apply changes**.

## Select, Move, and Copy Multiple Units

1. Drag from empty space to select units fully inside the box. Hold **Ctrl** while dragging to add them to the current selection. Use **Ctrl+A** to select all units, or **Ctrl+click** to toggle individual units. Click empty space to clear the selection.
2. Drag any selected unit to move the whole selection. Bend points on links between selected units move with them.
3. Press **Ctrl+C** and then **Ctrl+V**, or use **Copy** and **Paste** under **Diagram tools**. The editor selects the pasted units and offsets them from the originals. Links between copied units retain their properties and bend points. Links to units outside the selection stay in the original network.
4. You can paste into another document of the same coherence type in the same browser tab. Group moves and pastes each use one undo step. **Save .cometa** saves the resulting diagram.

## Arrange Selected Units

1. Select at least two units to show **Arrange selection** in the Properties panel. Align left, right, top, bottom, or along a shared center line. The commands use the outer bounds of the selection as a reference.
2. Select at least three units to enable **Distribute spacing**. Choose **Horizontal** or **Vertical** to make the gaps between unit edges equal. The first and last units along that axis stay in place.
3. Press **Ctrl+Z** to undo an entire alignment or distribution, or **Ctrl+Y** to redo it. Use **Save .cometa** to save the resulting layout.

## Snap Units to the Grid

Turn on **Snap to grid** in the diagram toolbar to show the grid. Drag a unit to snap its upper-left bounds to the nearest 24-unit grid point. When dragging a selection, the grabbed unit snaps and the rest of the group moves by the same amount. Bend points on links within the selection move with it. Turn the toggle off to drag freely. The moved positions are saved in `.cometa` and the drag remains one undo step.

## Lay Out the Diagram Automatically

Click **Auto layout** to arrange the whole network by its links and recalculate routes. The editor fits the new layout in the canvas. Use **Ctrl+Z** to restore the previous node positions and bend points in one step, or **Ctrl+Y** to reapply the layout. **Save .cometa** saves the new positions and routes.

## Export a Diagram for Publication

Click **SVG** or **PNG** in the diagram toolbar. The export frames the full network and includes the current coherence results shown on the nodes. The figure uses a white background and omits the editor panels, grid, and selection handles.

Use **SVG** for scalable line art and text. Use **PNG** for a raster copy. The browser normally renders the PNG at three times the SVG dimensions and scales large diagrams to fit within its export limits.

## Run from Visual Studio

1. Open `CoAgentLib.slnx` in Visual Studio 2026 version 18.12 or later with the .NET 11 SDK and **ASP.NET and web development** workload.
2. In Solution Explorer, expand **CoMeta**, right-click **CoMeta.Editor**, and select **Set as Startup Project**.
3. Select **CoMeta Editor** in the launch profile menu. Press **F5** to debug or **Ctrl+F5** to run without debugging.
4. If the browser does not open automatically, open [http://127.0.0.1:5178](http://127.0.0.1:5178). Stop the application from Visual Studio when finished.

The **CoMeta Editor** profile sets `DOTNET_ROOT_X64` relative to the editor project directory so the debugger can find a stable x64 .NET 11 SDK installed in the repository's `.dotnet` directory. A machine-wide installation of the stable .NET 11 SDK or .NET and ASP.NET Core runtimes also supports this profile. If you see `0x80008096`, rebuild the editor and check that the selected profile launches the `net11.0` output and can find the stable runtimes. [Troubleshoot .NET app launch failures](https://learn.microsoft.com/en-us/dotnet/core/runtime-discovery/troubleshoot-app-launch?pivots=os-windows)

The **CoMeta Editor** profile disables Hot Reload to avoid a Visual Studio Web Tools error that can occur when registering a `SelfHostWebServer` session. You can still set breakpoints and debug with **F5**. For compiled code changes, restart the debug session. If Visual Studio still reports the duplicate key after the profile changes, restart Visual Studio to clear the existing Web Tools session. [Configure Hot Reload](https://learn.microsoft.com/en-us/visualstudio/debugger/edit-and-continue)

If the editor reports that port `5178` is already in use, stop the previous CoMeta Editor instance in Visual Studio or in the terminal that started it before pressing **F5** again.

## Publish for Local Use

### Publish from Visual Studio

Right-click **CoMeta.Editor**, select **Publish**, and create a **Folder** profile. Select **Release** and choose one deployment mode in the profile settings.

| Mode | Setting | Runtime on the destination |
|---|---|---|
| Framework-dependent | Deployment mode **Framework-dependent** | Install the stable .NET 11 and ASP.NET Core runtimes. |
| Self-contained | Deployment mode **Self-contained**, target runtime **win-x64** | The published folder includes its own runtime for Windows x64. |

Select **Publish**, then copy the entire output folder, including `wwwroot`, to the destination. Start the application from that folder so it can find its browser assets. [Visual Studio folder profiles](https://learn.microsoft.com/en-us/aspnet/core/host-and-deploy/visual-studio-publish-profiles)

### Publish from PowerShell

For a framework-dependent folder, run this from the solution root.

```powershell
dotnet publish src/CoMeta/Editor/CoMeta.Editor.csproj -c Release --self-contained false -o artifacts/publish/cometa-editor
Set-Location artifacts/publish/cometa-editor
dotnet .\CoMeta.Editor.dll
```

For a self-contained Windows x64 folder, run this from the solution root.

```powershell
dotnet publish src/CoMeta/Editor/CoMeta.Editor.csproj -c Release -r win-x64 --self-contained true -o artifacts/publish/cometa-editor-win-x64
Set-Location artifacts/publish/cometa-editor-win-x64
.\CoMeta.Editor.exe
```

Both modes use the same local URL. Close the running instance before starting another copy on port 5178. The published output includes the seven coherence runtimes, the CoLib solver, built-in samples, and the USV patrol runtime with its models and rules. [Deployment modes](https://learn.microsoft.com/en-us/dotnet/core/deploying/)

## Troubleshoot a model

| Symptom | What to check |
| --- | --- |
| An edit seems to be missing | Use **Apply changes** for the selected element. Leave the threshold field to commit its value. Run the model again. |
| A result is missing after reopening | Recalculate the network. Save rule JSON files separately from the model and layout. |
| A .NET run differs from the editor | Compare saved file, threshold, runtime evidence, action availability and rule files. Check that you loaded the latest revision in the running simulator. |
| The simulator rejects a document | Check the network kind, registered plan IDs, goal IDs and referenced propositions. Read the error before editing another model. |

[Continue with the Programmer’s Manual](coagentlib.md)

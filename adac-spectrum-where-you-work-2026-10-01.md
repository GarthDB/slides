---
theme: default
title: Spectrum where you work
info: ADAC · October 1, 2026 · Garth Braithwaite
drawings:
  persist: false
transition: none
class: bg-[#171717] text-white
---

<!-- Copyright 2026 Adobe. All rights reserved. -->

<div class="text-sm tracking-widest uppercase text-blue-300 mb-8">ADAC / October 1, 2026</div>

# Spectrum where you work

<div class="text-2xl text-gray-300 mt-8">Compare differences. Look up decisions. Export context.</div>

<div class="mt-16 text-lg text-gray-400">
Garth Braithwaite<br>
Sr Staff Design Engineer · Spectrum Data Infrastructure
</div>

<!--
**0:00-2:00, including the next slide**

Some of you were here in July, when I talked about preparing Spectrum for AI.
That was mostly about the data underneath the system. Today I want to show what
that means in a designer's workflow.

The structured token backbone we discussed in July has landed. Instead of
treating a token's name as one long string, we can describe the decision it
represents and the context where it applies.

That gives us a way to compare Figma Variables with the data behind Spectrum,
find existing tokens from a description, and retrieve design guidance with its
source. We can also export context-specific values for other tools.

**Presenter reminder:** use the three verified CLI beats. No live Figma
export/edit/import. Keep the presenting terminal ready beside the slides.
-->

---
class: bg-[#171717] text-white
---

# A name can describe a decision

<div class="grid grid-cols-2 gap-10 mt-10 items-center">
<div>
  <div class="text-3xl font-mono text-blue-300 mb-8">overlay-opacity</div>
  <div class="text-xl text-gray-300 leading-relaxed">What it controls.<br>Where it applies.<br>Which context it belongs to.</div>
</div>
<div>

```json
{
  "name": {
    "property": "opacity",
    "anatomy": "overlay",
    "colorScheme": "light",
    "legacyKey": "overlay-opacity"
  },
  "value": "0.4"
}
```

</div>
</div>

<div class="text-sm text-gray-400 mt-8">A simplified excerpt from the token record.</div>

<!--
**Say**

In July I said the next piece was breaking token names into structured fields.
That backbone has landed. Here we can tell that this value is opacity, that it
belongs to an overlay, and that this is the light context. A different platform
can use its own naming without changing which decision we're talking about.

**Limits:** this is an excerpt, not the entire record. Concept identity is
separate from the display name. Do not promise every taxonomy edge case is
resolved or that stable identity prevents renaming.
-->

---
class: bg-[#171717] text-white
---

# Did that change happen on purpose?

<div class="text-xl text-gray-300 mt-5">The disabled control looks stronger in Figma than in the implementation.</div>

<div class="grid grid-cols-2 gap-8 mt-10">
  <div class="rounded-xl border border-gray-600 p-7">
    <div class="text-gray-400 text-lg">Baseline snapshot</div>
    <div class="text-6xl font-bold my-5">30%</div>
    <div class="font-mono text-green-300">match</div>
  </div>
  <div class="rounded-xl border border-blue-300 p-7">
    <div class="text-gray-400 text-lg">Edited snapshot</div>
    <div class="text-6xl font-bold my-5 text-blue-300">50%</div>
    <div class="font-mono text-blue-300">value-mismatch</div>
  </div>
</div>

<div class="mt-7 text-lg">A difference to review, not an automatically approved decision.</div>
<div class="mt-4 text-sm text-gray-400">Tool: <code>design-data figma diff</code> · Synthetic snapshots · Read-only</div>

<!--
**2:00-7:00**

**Story**

You're reviewing a dialog and notice its disabled controls look stronger than
they did last week. Someone may have changed a Figma variable while exploring
an idea. Meanwhile, the implementation still uses the original token value.

Before deciding which version is right, you need to know where they disagree.
The comparison makes that difference visible: this variable was 30%; now it's
50%. That gives the designer and engineer something specific to review together.

**Before the demo**

This is Spectrum Design Data's Figma comparison command. These are synthetic
snapshots shaped like a Figma response. I'm running them through the real
comparison tool. This is not a recording of a live Figma file.

**Switch to terminal**

```bash
bash "$ADAC_DIR/adac-demo.sh" figma
```

At `match`: "This variable agrees with the token data."

At `value-mismatch`: "Now we can see exactly what changed. Someone still needs
to decide whether that change is right."

**Fallback**

```bash
asciinema play "$ADAC_DIR/adac-figma-offline.cast"
```

Only one selected variable is shown, not whole-file parity. If a command fails,
switch to its recording immediately. Do not debug on screen.
-->

---
class: bg-[#171717] text-white
---

# Ask an agent: compare before changing

<div class="text-lg text-gray-400 mt-5">With Figma MCP and Spectrum Design Data MCP connected</div>

<div class="rounded-xl border border-blue-300 p-7 mt-8 text-xl leading-relaxed">
Read the variables applied to my selected Figma frame. Look up the corresponding Spectrum tokens and their contexts.<br><br>
For each verified match, show the Figma value, the Spectrum value, and whether they agree. Normalize units before comparing.<br><br>
If a token mapping or mode is unclear, tell me what you couldn't verify. Don't guess or change anything.
</div>

<div class="mt-6 text-base text-gray-400">Figma MCP reads the design. Spectrum Design Data MCP supplies token data.</div>

<!--
This is an example agent prompt, not a recorded or verified agent session.
It needs both MCP servers. Spectrum Design Data MCP alone cannot read the
Figma file or run the CLI figma diff command.
The Figma desktop bridge reads applied variables on the selected node; it does
not establish whole-file parity. The agent should only compare verified
mappings and contexts, and say when it cannot.
This prompt requests read-only inspection, not export, import, or approval.
Use it to explain the agent equivalent of the comparison story.
-->

---
class: bg-[#171717] text-white
---

# Plausible isn't enough

<div class="text-xl text-gray-300 mt-5">Did the assistant look up Spectrum, or invent a value?</div>

<div class="grid grid-cols-2 gap-8 mt-10">
  <div class="rounded-xl border border-gray-600 p-6">
    <div class="text-gray-400 text-sm mb-4">BROAD REQUEST</div>
    <div class="text-xl mb-6">“Primary CTA button background color”</div>
    <div class="font-mono text-base leading-loose">
      background-base-color<br>
      background-layer-1-color<br>
      background-opacity-default
    </div>
    <div class="text-gray-400 mt-5">Similarity: ~0.15 · weak candidates</div>
  </div>
  <div class="rounded-xl border border-blue-300 p-6">
    <div class="text-blue-300 text-sm mb-4">MORE SPECIFIC REQUEST</div>
    <div class="text-xl mb-6">“Accent background hover”</div>
    <div class="font-mono text-base text-blue-300 leading-loose">accent-background-color-hover</div>
    <div class="text-gray-400 mt-5">Similarity: ~0.27 · three context records</div>
  </div>
</div>

<div class="mt-6 text-sm text-gray-400">Tool: <code>design-data suggest</code> · Deterministic word-overlap ranking</div>

<!--
**7:00-12:00, including the next slide**

**Story**

You're working on a screen with an AI assistant. You ask for a primary action,
and it suggests a color that looks reasonable. But you don't know whether it
used a Spectrum token or invented a value.

You want the assistant to show its work: retrieve token candidates, name them,
and show the guidance behind their use. A broad request may still produce weak
matches. You can refine the request, inspect the context, and check the rule
about competing high-attention elements before choosing.

**Say**

Instead of asking the agent to sound like it knows Spectrum, I want it to look
Spectrum up. Here I'm showing the deterministic CLI lookup directly.

**Switch to terminal**

```bash
bash "$ADAC_DIR/adac-demo.sh" questions
```

Broad result: "This first answer isn't good enough to choose a CTA token."
Specific result: "A more specific description helps, and I still need to check
the context."

Scores measure similarity, not design correctness. Repeated names are different
context records, not three independent recommendations.

**Fallback**

```bash
asciinema play "$ADAC_DIR/adac-questions.cast"
```

The same CLI beat includes the guideline excerpt on the next slide.
-->

---
class: bg-[#171717] text-white
---

# Check the guidance and its source

<div class="text-3xl leading-relaxed mt-12 max-w-3xl">
“As a general rule, only one element or group of elements should have high attention on a page.”
</div>

<div class="mt-8 text-xl text-gray-300">Attention hierarchy / Spectrum 2</div>
<a class="text-sm text-blue-300" href="https://spectrum.adobe.com/foundations/attention-hierarchy">spectrum.adobe.com/foundations/attention-hierarchy</a>

<div class="mt-10 text-base text-gray-400">
MCP tools: <code>primer</code> · <code>suggest_token</code> · <code>list_guidelines</code> · <code>describe_guideline</code>
</div>

<!--
**Say**

Guidance is available too. I can check the source behind the agent's
recommendation instead of taking its summary on trust.

The published page is now at spectrum.adobe.com/foundations/attention-hierarchy.
The frozen demo data and existing recordings still contain the old internal
source URL. Point to the current public link on this slide.

The token lookup helps me find candidates. The guidance helps me check how I use
them. Neither replaces understanding the design.

**Tools**

- `primer`: dataset overview, contexts, taxonomy, provenance.
- `suggest_token`: deterministic candidate ranking.
- `list_guidelines`: available designing guidelines.
- `describe_guideline`: attention-hierarchy text and source URL.

These MCP calls worked in this Copilot session against embedded data 3.3.0.
Today's CLI fallback reads the frozen local guideline with Node; it is not an
MCP call or a recording of an agent conversation.

**Optional agent prompt, only if already ready**

Find three token candidates for "primary CTA button background color." Show the
names and similarity scores. Don't choose one for me or invent a token. Then
retrieve the attention-hierarchy guideline, show its source URL, and quote the
rule about how many high-attention elements should be on a page.

If the agent invents an answer or ignores the lookup, use the CLI immediately.
-->

---
class: bg-[#171717] text-white
---

# Ask an agent: show your sources

<div class="text-lg text-gray-400 mt-5">With Spectrum Design Data MCP connected</div>

<div class="rounded-xl border border-blue-300 p-7 mt-8 text-xl leading-relaxed">
Find three token candidates for “primary CTA button background color.” Show their names, contexts, and similarity scores. Don't choose one for me.<br><br>
Then look up “accent background hover” and explain any repeated names.<br><br>
Retrieve the attention-hierarchy guideline, show its stored source URL, and quote the rule about high-attention elements. Don't invent a token or a source.
</div>

<div class="mt-6 text-base text-gray-400">MCP tools: <code>suggest_token</code> · <code>describe_guideline</code> · dataset overview via <code>primer</code></div>

<!--
The broad lookup can return weak candidates; that is useful evidence rather
than an error to hide. Similarity scores are not probabilities of correctness.
The more specific lookup can return records with the same name in different
contexts. Ask the agent to make those distinctions visible.
The embedded guideline may still return its older internal source URL.
The current public page is spectrum.adobe.com/foundations/attention-hierarchy.
This is an example prompt; the underlying lookup and guideline tools were
exercised, but this exact agent conversation has not been rehearsed.
-->

---
class: bg-[#171717] text-white
---

# Same decision, different context

<div class="text-xl text-gray-300 mt-5">An overlay needs different values in light and dark themes.</div>

<div class="grid grid-cols-2 gap-8 mt-10">
  <div class="rounded-xl bg-white text-gray-900 p-7">
    <div class="text-lg">Light context</div>
    <div class="text-6xl font-bold my-5">40%</div>
    <div class="font-mono text-base">overlay-opacity</div>
    <div class="font-mono text-sm mt-4">$value: 0.4 · $type: "number"</div>
  </div>
  <div class="rounded-xl border border-gray-500 bg-gray-800 p-7">
    <div class="text-lg">Dark context</div>
    <div class="text-6xl font-bold my-5">60%</div>
    <div class="font-mono text-base">overlay-opacity</div>
    <div class="font-mono text-sm mt-4">$value: 0.6 · $type: "number"</div>
  </div>
</div>

<div class="mt-7 text-sm text-gray-400">Tool: <code>design-data query --format dtcg</code> · Context-specific exports</div>

<!--
**12:00-17:00, including the next slide**

**Story**

You're designing an overlay that appears in both light and dark themes. Using
the same opacity in both doesn't give you the intended result. You need
different values without treating them as two unrelated design decisions.

The data can describe one overlay-opacity concept with a value for each
context. Other tooling can consume the selected value in a defined format.
Platform profiles offer a place to express platform-specific choices too,
although the profiles shown today are still incubating.

**Before the demo**

I'm using Spectrum Design Data's query command to export a value for a
particular context, then list and select a platform profile.

**Switch to terminal**

```bash
bash "$ADAC_DIR/adac-demo.sh" platforms
```

At light/dark: "Sharing a design decision doesn't mean using the same value
everywhere. The light context is 40% opacity and the dark context is 60%. Both
belong to the same concept."

This is the DTCG interchange format. It gives other token tooling a defined way
to read the value and its type. Do not call it a ratified W3C standard.

**Fallback**

```bash
asciinema play "$ADAC_DIR/adac-platforms.cast"
```

The cards illustrate the contexts; they are not rendered overlay previews.
-->

---
class: bg-[#171717] text-white
---

# Room for platform choices

<div class="grid grid-cols-2 gap-8 mt-12">
  <div class="rounded-xl border border-gray-600 p-8">
    <div class="text-2xl mb-5">React Spectrum</div>
    <div class="text-blue-300">Incubating profile</div>
  </div>
  <div class="rounded-xl border border-gray-600 p-8">
    <div class="text-2xl mb-5">Web Components</div>
    <div class="text-blue-300">Incubating profile</div>
  </div>
</div>

<div class="text-xl mt-10">Shared foundation, with a place for platform-specific data.</div>
<div class="text-gray-400 mt-5">Today's example selects a profile. It adds no custom value override.</div>
<div class="text-sm text-gray-400 mt-5">Tools: <code>design-data platform list</code> · <code>design-data query --platform web-components</code></div>

<!--
**Say**

Platforms can add their own naming, values, and data on top of the shared
foundation. React Spectrum and Web Components profiles are currently incubating
here. That gives us somewhere to try the model before asking those teams to own
it.

**Limits**

The Web Components light value remains 0.4; this example has no custom override.
Profile selection is not evidence of production adoption by these teams.
Do not claim web, iOS, and Android have all adopted this.

If time is tight, skip this slide and say one sentence about incubation.
Move to the close by minute 17.
-->

---
class: bg-[#171717] text-white
---

# Ask an agent: resolve the context

<div class="text-lg text-gray-400 mt-5">With Spectrum Design Data MCP connected</div>

<div class="rounded-xl border border-blue-300 p-7 mt-8 text-xl leading-relaxed">
Look up overlay-opacity in Spectrum. Retrieve its light and dark values for desktop scale and regular contrast.<br><br>
Show the token name, value, and context side by side. Explain why the same concept can have different values.<br><br>
If you can't verify a context, say so. Don't assume a platform override or claim that a team has adopted these values.
</div>

<div class="mt-6 text-base text-gray-400">MCP token lookup and resolution. Platform-profile selection and native DTCG export were CLI demos.</div>

<!--
This prompt illustrates the context-resolution part of the story, not a
platform-manifest selection tool. The connected Spectrum Design Data MCP
does not expose the CLI platform list or query --platform command.
Ask for actual data and contexts instead of model-generated defaults.
The MCP embedded snapshot can differ from the frozen CLI demo dataset.
This exact agent prompt has not been rehearsed; do not promise its returned
values must match the frozen dataset.
-->

---
class: bg-[#171717] text-white
---

# Easier to inspect, still yours to decide

<div class="text-2xl text-gray-300 mt-12 leading-loose">
See the difference.<br>
Check the candidates and the source.<br>
Get the value for the context.
</div>

<div class="text-xl mt-10 text-blue-300">None of this replaces design review.</div>
<div class="text-lg text-gray-400 mt-7">If it touches a problem in your workflow, come find me afterward.</div>

<!--
**17:00-18:00**

**What's next, briefly**

We're also working on generating the S2 Tokens reference file from the data,
connecting components to their implementations, and modeling adaptive
components. The generated reference file has a verified prototype, but broader
coverage and the plugin workflow still need work. I'm not announcing a rollout
today.

**Close**

The useful part is making the data and the reasons behind a choice easier to
inspect. It doesn't replace design review.

If any of this touches a problem you're dealing with, come find me afterward.
I'd be interested in where it helps, and where it doesn't fit your workflow.

Move to Q&A by minute 18. Awareness only, not a request for adoption.
-->

---
class: bg-[#171717] text-white
layout: center
---

# Questions

<div class="text-xl text-gray-300 mt-8">Where would this help in your workflow?</div>

<!--
**18:00-25:00**

**Does this make Figma stop being the source of truth?**

The tooling doesn't decide ownership. It lets us compare data and generate
changes for review. Changes to an established team's authoring or publishing
workflow need an explicit agreement with that team.

**Can I use this tomorrow?**

Read tools can retrieve candidates and guidelines in a configured MCP client.
Figma export/import needs a suitable file, API access, and a reviewed setup.
It is not a one-click replacement for the current library workflow.

**Will an agent rename tokens without us noticing?**

Read tools do not rename anything. Authoring tools can change data when enabled;
those still need review. Stable concept identity is not an approval mechanism.

**Can validation guarantee the AI chose the right thing?**

No. Structural validation and design judgment are separate. A valid token can
still be the wrong choice for an interface.

**Why did the plain-language query return a weak match?**

It uses deterministic word-overlap ranking. It doesn't infer the entire
interaction, component, or accessibility requirement.

**Is this specific to Claude?**

No. MCP works with compatible clients. The CLI lookup works without a model.

**Why not a live Figma round trip today?**

API access worked, but the export/diff sequence did not pass rehearsal.
No variables were changed. We chose the verified comparison instead.
-->

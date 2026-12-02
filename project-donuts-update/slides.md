---
theme: default
title: Spectrum Design Data — Project Donuts update
aspectRatio: 16/9
canvasWidth: 1280
transition: fade
# Set the Hub URL you'll open during the demo (shown on slide 3). Leave empty to show a placeholder.
demoUrl: 'https://design-data-visual-render.entapp.adproto.com/'
---

<div class="eyebrow">Project Donuts · Spectrum Design Data</div>

# Review design decisions before implementation

Teams need a concrete way to look at visual decisions without waiting for a full code build.

<!--
Hi everyone, quick update on Spectrum Design Data for Project Donuts.

It's the effort to describe Spectrum's design decisions as structured data.

The problem I'm trying to help with is simple. Today, we often can't really see a visual decision, like button spacing, until someone has built it. That's late. I want us to review decisions earlier.
-->

---

<div class="eyebrow">Visual recipes</div>

# Tokens describe values. Recipes describe how they fit together.

<div class="row">
  <div class="box"><b>Design tokens</b><span>colors, sizes, spacing</span></div>
  <div class="op">+</div>
  <div class="box"><b>Component structure</b><span>parts and arrangement</span></div>
  <div class="op">→</div>
  <div class="box hl"><b>Visual recipe</b><span>the design specification</span></div>
  <div class="op">→</div>
  <div class="box"><b>Rendered component</b><div class="btn">Button</div></div>
</div>

<div class="note">Illustrative only. A recipe is a design spec, not production UI code.</div>

<!--
Here's the idea in plain language. Tokens are values: a color, a size, a gap.

A visual recipe does. It lists a component's parts, how they're arranged, and which tokens decide how each part looks.

Put tokens and structure together, and you get a recipe we can render, so you can actually see it.

One important point: a recipe describes the design specification. It isn't the production UI code.
-->

---

<div class="eyebrow">Hub demo</div>

# See the decision. Inspect its source.

<div class="steps">
<div><b>1</b>Pick one component</div>
<div><b>2</b>Change one option or state</div>
<div><b>3</b>Inspect one detail, like spacing or color</div>
</div>

<div class="url">{{ $slidev.configs.demoUrl || 'set demoUrl in slides.md' }}</div>

<!--
Now a quick look at the Hub. I'll switch to the browser for about a minute. [Switch to browser.]

I'll open Button. [Open Button, Specs & Tokens tab.] Here it's rendered in every state: default, hover, down, focus, disabled.

Now I'll change one option, Size, from Medium to another size. [Change Size.] The rendering updates.

Then I'll scroll to Resolved tokens. [Scroll to the table.] Height is 32 pixels, and it points to a named token. Left padding is 12 pixels, also a named token.

So what you see traces back to the underlying design data. [Return to slides.]
-->

---

<div class="eyebrow">Why it helps</div>

# Ask the design question sooner

<div class="q">Does this spacing work in this configuration?</div>
<div class="q">Is this difference between states intentional?</div>
<div class="q">Does this look consistent with its neighbors?</div>

<!--
So what do we do with that? We ask the design questions sooner.

Does this spacing work in this configuration? Is this difference between states intentional?

When the data is rendered, designers and PMs have a shared reference to point at. It's easier to spot visual gaps and inconsistencies together, before anyone writes the full implementation.

A caveat: this doesn't replace implementation, interaction testing, or accessibility testing. It's an earlier checkpoint, not a substitute for those.
-->

---
layout: center
---

<div class="eyebrow">Current focus</div>

# Make Spectrum's decisions easier to review

Visual recipes and the Hub: making design decisions visible and inspectable.

<!--
To wrap up: our current focus is visual recipes and the Hub, as a way to make Spectrum's design decisions visible and something anyone can inspect.

Thanks for watching.
-->

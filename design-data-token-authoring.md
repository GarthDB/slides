---
theme: apple-basic
class: text-center
highlighter: shiki
lineNumbers: false
info: |
  ## The Path to Design Data and Token Authoring
  Moving from manual token authoring (Tokens Studio) to improved, data-driven token authoring
drawings:
  persist: false
transition: slide-left
title: The Path to Design Data and Token Authoring
mdc: true
---

# The Path to Design Data and Token Authoring

**Moving from manual authoring to structured, validated design data**

Spectrum Engineering Huddle

<div class="pt-12">
  <span @click="$slidev.nav.next" class="px-2 py-1 rounded cursor-pointer" hover="bg-white bg-opacity-10">
    Press Space for next page <carbon:arrow-right class="inline"/>
  </span>
</div>

<!--
Welcome everyone! Today I'm excited to share our vision for moving beyond Tokens Studio to a more structured, improved approach to token authoring.

This is about building smarter systems with better guardrails and validation.
-->

---
layout: default
---

# Current State: Token Workflow

**How we author tokens today**

<div 
  v-click 
  class="transition-transform duration-500"
  :class="$clicks === 0 ? '' : 'translate-x-[-300px]'"
>

```mermaid {scale: 0.8}
flowchart LR
    Figma[Figma Design Files] -->|Tokens Studio Plugin| TokensStudio[Tokens Studio Data Repo]
    TokensStudio -->|Automated Sync| SpectrumDesignData[spectrum-design-data]
    SpectrumDesignData -->|Build & Publish| NPM["@adobe/spectrum-tokens (NPM)"]
    NPM --> iOS[Spectrum iOS]
    NPM --> Android[Spectrum Android]
    NPM --> WebComp[Spectrum Web Components]
    NPM --> CSS[Spectrum CSS]
```

</div>

**Key Points:**
- Tokens Studio has served us well for manual token authoring
- Generic tool, not Spectrum-specific
- Limited validation and guardrails for designers
- Engineers struggle to find and understand token relationships

<!--
Let's start by understanding where we are today. This diagram shows our current token workflow.

Designers use Tokens Studio in Figma, which syncs to our repos, gets built, and distributed to all platforms.

It works, but has limitations - it's a generic tool without Spectrum-specific validation.
-->

---
layout: center
class: text-center
---

# The Opportunity

## Structured Design Data

<v-clicks>

**Challenge:** Token authoring happens in isolation from component structure

**Opportunity:** What if tokens were _generated_ from component structure?

**Vision:** Design data as the foundation

Component Options + Anatomy → Tokens

</v-clicks>

<!--
Here's the opportunity: instead of manually authoring tokens in isolation, what if we could generate them from structured component data?

This would give us automatic relationships, better validation, and easier discovery.
-->

---
layout: default
---

# Benefits of Structured Data

**Why this matters for engineering teams**

<v-clicks>

- ✅ **Guardrails for designers** - Valid values only, can't create invalid tokens
- ✅ **Validation at authoring time** - Catch issues before they reach production
- ✅ **Easier token discovery** - Predictable, consistent naming structure
- ✅ **Automatic relationships** - Explicit connections between tokens and components

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-50 dark:bg-blue-900 rounded">

**Key Message:** We're not just replacing Tokens Studio—we're building a smarter, validated system

</div>

</v-click>

<!--
Let's focus on the benefits for you, the engineering teams.

With structured data, designers get guardrails - they can only use valid values. Validation happens at authoring time, not when you're integrating. Token discovery becomes easier with predictable naming. And relationships between tokens and components become explicit and documented.

We're not just swapping tools - we're fundamentally improving the system.
-->

---
layout: section
---

# The Three-Step Journey

From manual authoring to improved authoring

---
layout: default
---

# Step 1: Component Options Editor

## ✅ Available Now

**Figma plugin for authoring component option schemas**

```mermaid {scale: 0.7}
flowchart TD
    Designer[Designer in Figma] -->|Uses Plugin| Editor[Component Options Editor]
    Editor -->|Authors| Schema[Component Schema JSON]
    Schema -->|Defines| Options[Button: size, variant, state, disabled]
    
    subgraph validation[Built-in Validation]
        Schema -->|Uses| Registry[Design System Registry]
        Registry -->|Validates| Terms[Valid sizes: s, m, l, xl]
    end
```

**Key Features:**
- Real-time validation using Design System Registry
- Visual form editor + JSON editor
- Data stored directly in Figma pages
- Available at: `tools/component-options-editor/`

<!--
Step 1 is already complete! The Component Options Editor is a Figma plugin that lets designers author structured component schemas.

It validates in real-time against our Design System Registry, which means designers can't accidentally create invalid option values.

It has both a visual form editor and a JSON editor for flexibility.

This is live and ready to use today.
-->

---
layout: default
---

# Step 2: Component Anatomy Editor

## 🎯 Next Step

**Figma plugin for defining component anatomical structure**

```mermaid {scale: 0.8}
graph TD
    Button[Button Component] --> Control[Control]
    Button --> Icon[Icon]
    Button --> Label[Label]
    Button --> Edge[Edge]
    
    Control --> ControlBg[Background]
    Control --> ControlBorder[Border]
    
    Icon --> IconVisual[Visual]
    
    Label --> LabelText[Text]
```

**What it will create:**
- Hierarchical structure of component parts
- 24 standardized anatomy terms (edge, visual, control, icon, label, etc.)
- Spatial relationships between parts
- Foundation for generating token names automatically

<!--
Step 2 is the Anatomy Editor - this is our next major milestone.

It will let designers define the hierarchical structure of components using standardized anatomy terms.

We already have 24 anatomy terms defined in our registry - things like edge, visual, control, icon, label.

This structure becomes the foundation for automatically generating token names with clear relationships.
-->

---
layout: default
---

# Step 3: Token Authoring from Structured Data

## 🚀 The Vision

**Component Options + Anatomy → Improved Token Authoring**

<v-clicks>

1. Designer defines component structure (anatomy)
2. Designer defines component options (size, variant, state)
3. System generates token names and relationships automatically
4. Validation ensures consistency across all tokens

</v-clicks>

<v-click>

**Example:**

`menu-item-background-color-hover`

Generated from:
- Component: `menu-item`
- Anatomy: `background` part
- Options: `color` property + `hover` state

</v-click>

<!--
Step 3 brings it all together. Once we have component options and anatomy defined, we can author tokens from that structured data.

The system takes the structured data and creates token names that follow the component structure.

For example, "menu-item-background-color-hover" is generated from the anatomy (background part) combined with the options (color property in hover state).

Token names become predictable and self-documenting.
-->

---
layout: default
---

# Architecture: How It All Connects

```mermaid {scale: 0.55}
flowchart TB
    subgraph FigmaLayer[Figma Authoring Layer]
        OptionsEditor[Component Options Editor]
        AnatomyEditor[Component Anatomy Editor]
    end
    
    subgraph DataLayer[Structured Design Data]
        ComponentOptions[Component Options JSON]
        AnatomyData[Anatomy Structure JSON]
        Registry[Design System Registry]
    end
    
    subgraph TokenAuthoring[Token Authoring Engine]
        Generator[Token Generator]
        Validator[Schema Validator]
        Relationship[Relationship Builder]
    end
    
    subgraph OutputLayer[Distribution]
        Tokens[Design Tokens]
        NPMPackage["@adobe/spectrum-tokens (NPM)"]
    end
    
    OptionsEditor -->|Exports| ComponentOptions
    AnatomyEditor -->|Exports| AnatomyData
    ComponentOptions --> Generator
    AnatomyData --> Generator
    Registry -->|Validates| Generator
    Generator --> Validator
    Validator --> Relationship
    Relationship --> Tokens
    Tokens --> NPMPackage
```

<!--
Here's the complete architecture diagram showing how everything connects.

Designers use the Figma plugins to create structured data. That data flows through our token authoring engine with multiple validation steps. The output is the same NPM package you already consume, but generated from validated, structured data instead of manually authored.
-->

---
layout: two-cols
---

# Benefits for Engineering Teams

## What You Gain

**🔍 Improved Discoverability**
- Token names follow consistent, predictable structure
- Infer token names from component structure
- Better IDE autocomplete

**✅ Built-in Validation**
- Invalid tokens can't be created
- Type checking at authoring time
- Reduces bugs from typos

**📚 Self-Documenting**
- Token relationships are explicit
- Anatomy shows how parts connect
- Options show all valid values

::right::

## What You Gain (continued)

**🔄 Consistency Across Platforms**
- Same structured data for all platforms
- Platform-specific transformations handled by SDK
- Aligns with Multiplatform SDK Strategy

**🚀 Faster Development**
- Less time searching for tokens
- Clear token relationships
- Validation catches issues early

**🔧 Easier Maintenance**
- Component changes propagate automatically
- Deprecations tracked and validated
- Clear migration paths

<!--
Let me emphasize the benefits for your teams specifically.

Discovery gets easier - token names become predictable. Validation happens at authoring time, not runtime. Relationships are explicit and documented.

Consistency across platforms improves. Development gets faster because you spend less time hunting for the right token.

And maintenance becomes easier because changes propagate automatically and deprecations are tracked properly.
-->

---
layout: default
---

# Complete Data Flow

<div 
  v-click 
  class="transition-transform duration-500"
  :class="$clicks === 0 ? '' : 'translate-y-[-200px]'"
>

```mermaid {scale: 0.45}
flowchart TD
    subgraph DesignAuthoring[Design Authoring]
        Designer[Designer in Figma]
        OptionsPlugin[Component Options Plugin]
        AnatomyPlugin[Anatomy Plugin]
    end
    
    subgraph ValidationLayer[Validation Layer]
        Registry[Design System Registry]
        Schemas[JSON Schemas]
    end
    
    subgraph DataStorage[Data Storage]
        OptionData[Component Options JSON]
        AnatomyData[Anatomy Data JSON]
        TokenData[Token Definitions]
    end
    
    subgraph GenerationBuild[Generation & Build]
        TokenGen[Token Generator]
        Builder[Manifest Builder]
    end
    
    subgraph DistributionLayer[Distribution]
        DesignDataRepo[spectrum-design-data Repo]
        NPMPackage["@adobe/spectrum-tokens (NPM)"]
    end
    
    subgraph PlatformConsumption[Platform Consumption]
        iOS[Spectrum iOS]
        Android[Spectrum Android]
        WebComp[Web Components]
        SpectrumCSS[Spectrum CSS]
    end
    
    Designer -->|Authors| OptionsPlugin
    Designer -->|Authors| AnatomyPlugin
    
    OptionsPlugin -->|Validates against| Registry
    AnatomyPlugin -->|Validates against| Registry
    
    OptionsPlugin -->|Saves to| OptionData
    AnatomyPlugin -->|Saves to| AnatomyData
    
    OptionData -->|Input| TokenGen
    AnatomyData -->|Input| TokenGen
    Registry -->|Validates| TokenGen
    
    TokenGen -->|Generates| TokenData
    TokenData --> Builder
    Builder --> DesignDataRepo
    DesignDataRepo -->|Publishes| NPMPackage
    
    NPMPackage --> iOS
    NPMPackage --> Android
    NPMPackage --> WebComp
    NPMPackage --> SpectrumCSS
```

</div>

<!--
This is the complete end-to-end data flow from authoring to consumption.

Key points: validation happens at multiple stages. Component structure drives everything. The distribution model stays exactly the same - no disruption to your existing integration.
-->

---
layout: default
---

# Questions & Discussion

<!--
Let's open it up for questions.

Anticipated questions:

Q: Does this replace Tokens Studio immediately?
A: No, gradual transition. Tokens Studio continues to work.

Q: Will existing tokens break?
A: No. Distribution model stays the same. Only authoring changes.

Q: Can we customize per platform?
A: Yes! The Multiplatform SDK Strategy supports platform-specific transformations.

Q: What about edge cases?
A: System will support both generated tokens and manually authored tokens for edge cases.

Q: How do we migrate?
A: Gradually. We'll provide tooling to analyze existing tokens and suggest structure.
-->

---
layout: default
---

# Thank You

**Let's build a better design data system together**

Feedback and questions welcome!

<!--
Thank you all for your time. I'm excited to work with all of you to make this vision a reality.

Let's build a better design data system together.
-->

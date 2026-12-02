# The Path to Design Data and Token Authoring

Presentation for Spectrum Engineering Huddle

## Overview

This presentation explains the vision for moving from manual token authoring (Tokens Studio) to improved, data-driven token authoring using structured component data.

**Target Audience:** Spectrum engineering teams (iOS, Android, Web Components, CSS)  
**Duration:** 10 minutes + Q&A  
**Presenter:** Garth Braithwaite

## Key Messages

1. We're not just replacing Tokens Studio—we're building a smarter, validated system
2. Component Options Editor is available now (Step 1 complete)
3. Component Anatomy Editor is next (Step 2)
4. Token authoring will be automated from structured data (Step 3)

## Running the Presentation

### Development Mode (Live Editing)

```bash
cd ~/Spectrum/slides
npm run dev:token-authoring
```

This opens the presentation in your browser with hot-reload enabled.

### Build for Deployment

```bash
npm run build:token-authoring
```

Outputs to `dist/token-authoring/`

### Export to PDF

```bash
npm run export:token-authoring
```

Exports to `exports/design-data-token-authoring.pdf`

## Presentation Structure

1. **Title Slide** - Introduction
2. **Current State** - Token workflow with Tokens Studio
3. **The Opportunity** - Structured design data vision
4. **Benefits** - Why this matters for engineering teams
5. **Step 1: Component Options Editor** - Available now ✅
6. **Step 2: Component Anatomy Editor** - Next step 🎯
7. **Step 3: Token Authoring** - The vision 🚀
8. **Architecture** - How it all connects
9. **Engineering Benefits** - Detailed benefits for teams
10. **Complete Data Flow** - End-to-end architecture
11. **Roadmap** - Timeline and next steps
12. **Key Takeaway** - Summary message
13. **Q&A** - Questions and discussion
14. **Thank You** - Closing

## Presenter Notes

Each slide includes detailed presenter notes (visible in presenter mode). Press `P` during the presentation to open presenter mode with notes and timer.

### Key Timing (10 minutes total)

- Slides 1-4: 2 minutes (Current state + Opportunity)
- Slides 5-7: 4 minutes (The three steps)
- Slide 8-9: 2 minutes (Architecture + Benefits)
- Slides 10-11: 1.5 minutes (Data flow + Roadmap)
- Slides 12-14: 30 seconds (Closing + Q&A setup)

## Key Files Referenced

- Component Options Editor: `tools/component-options-editor/`
- Design System Registry: `packages/design-system-registry/`
- Anatomy Terms: `packages/design-system-registry/registry/anatomy-terms.json`
- Multiplatform Strategy: `SPECTRUM_MULTIPLATFORM_SDK_STRATEGY.md`
- Token Workflow Wiki: https://github.com/adobe/spectrum-design-data/wiki/Token-Workflow-Diagram

## Anticipated Questions & Answers

### Q: Does this replace Tokens Studio immediately?
**A:** No, it's a gradual transition. Tokens Studio continues to work while we build and validate the new system.

### Q: Will existing tokens break?
**A:** No. The distribution model stays the same (`@adobe/spectrum-tokens` on NPM). Only the authoring process changes.

### Q: Can we customize tokens per platform?
**A:** Yes! The Multiplatform SDK Strategy supports platform-specific transformations and extensions.

### Q: What if our team needs tokens that don't fit the component structure?
**A:** The system will support both generated tokens (from component data) and manually authored tokens for edge cases.

### Q: How do we migrate existing components?
**A:** Migration will be gradual. We'll provide tooling to analyze existing tokens and suggest component structure.

## Diagrams Included

All diagrams are rendered using Mermaid:

1. **Current Token Workflow** - Figma → Tokens Studio → NPM → Platforms
2. **Component Options Editor Flow** - Designer → Plugin → Schema → Validation
3. **Component Anatomy Structure** - Button component breakdown
4. **Token Authoring Architecture** - Options + Anatomy → Generator → Tokens
5. **Complete Data Flow** - End-to-end system architecture

## Technical Details

- **Theme:** apple-basic
- **Transitions:** slide-left
- **Syntax Highlighting:** shiki
- **Diagrams:** Mermaid (all diagrams render natively)
- **Slides:** 14 total (including title and closing)

## Next Steps After Presentation

1. Share slides with attendees
2. Set up feedback channels (Slack, GitHub Discussions)
3. Schedule follow-up demos for interested teams
4. Begin gathering requirements from engineering teams
5. Create prototype of anatomy editor based on feedback

## Credits

Based on research and planning from the `spectrum-design-data` repository:
- Token workflow analysis
- Component Options Editor implementation
- Design System Registry architecture
- Multiplatform SDK Strategy

---

**Presentation created:** February 2026  
**Last updated:** February 2026

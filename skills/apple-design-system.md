# Apple Design System Skill

This skill provides the core design tokens and philosophy for creating Apple-inspired user interfaces within the Stitch ecosystem.

## Core Design Tokens

- **Primary Accent**: `#0071e3` (Apple Blue)
- **Backgrounds**: 
    - Light: `#f5f5f7`
    - Dark: `#000000`
- **Typography**: 
    - Font: `SF Pro` (Fallback: `Inter`)
    - Headline tracking: Tight (-0.28px at 56px)
    - Body tracking: Tight (-0.374px at 17px)
- **Shapes**: 
    - Standard Radius: `8px`
    - Pill Radius: `980px`

## Design Instructions & Engines

This skill is powered by high-fidelity community engines. You can direct agents to utilize these specific skills for implementation:

1.  **Apple HIG Designer** ([apple-hig-designer](file:///Users/whinz/.gemini/skills/apple-hig-designer)): Use for strictly following Apple's Human Interface Guidelines.
2.  **Liquid Glass Design** ([liquid-glass-design](file:///Users/whinz/.gemini/skills/liquid-glass-design)): Use for Apple's signature translucency and spatial blurs.
3.  **Strategic Narrative** ([strategic-narrative](file:///Users/whinz/.gemini/skills/strategic-narrative)): Use for framing products through conflict, choice, and consequence (P8 style).

## Design Instructions (Markdown)

Copy and paste the following into the `designMd` field of a Stitch Design System:

```markdown
# Visual Theme & Atmosphere
Apple's website is a masterclass in controlled drama — vast expanses of pure black and near-white serve as cinematic backdrops for products...
(Full content from DESIGN.md goes here)
```

## How to use
Tell your agent: "Apply the Apple design system from our skills tree to this screen."

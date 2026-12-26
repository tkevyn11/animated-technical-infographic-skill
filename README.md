# Animated Infographic & Diagram Maker

Turn complex ideas, processes and workflows into clear animated infographics, seamless GIFs and visual explainers.

This reusable AI-agent skill also supports still diagrams and short videos. The original repository and skill command (`$animated-technical-infographic`) remain unchanged for compatibility.

It is designed for subjects such as AI systems, RAG pipelines, cloud architectures, software workflows, medical education, scientific concepts, and other information-heavy explainers.

## What it produces

- Static infographic posters as PNG, JPEG, or SVG
- Animated infographic videos as MP4 or WebM
- Short looping GIFs
- Interactive HTML/SVG diagrams
- Lottie animations when requested
- A poster-frame PNG alongside an animated deliverable when useful

The skill prioritizes factual accuracy, mobile readability, editable vector components, unambiguous connectors, and meaningful motion. It separates still-preview approval from animation so that accepted copy, iconography, and layout are not accidentally changed.

## Installation

Clone this repository into your Codex skills directory.

### Windows PowerShell

```powershell
git clone https://github.com/tkevyn11/animated-technical-infographic-skill.git "$env:USERPROFILE\.codex\skills\animated-technical-infographic"
```

### macOS or Linux

```bash
git clone https://github.com/tkevyn11/animated-technical-infographic-skill.git ~/.codex/skills/animated-technical-infographic
```

Restart Codex if the skill does not appear immediately.

## Usage

Invoke the skill explicitly with `$animated-technical-infographic` and provide the topic, audience, workflow, exact facts, visual preferences, and desired output format.

Example:

```text
Use $animated-technical-infographic to create an animated technical
architecture infographic explaining an enterprise RAG workflow.

Audience: engineering leaders
Stages: data sources, ingestion, chunking, embeddings, vector search,
prompt assembly, model response, monitoring, and re-indexing
Style: clean pastel enterprise design
Format: 1080×1350 MP4 for LinkedIn, plus a poster-frame PNG
```

Medical education example:

```text
Use $animated-technical-infographic to create an educational animated
workflow explaining how insulin regulates blood glucose. Use only the
facts and sources I provide, clearly distinguish organs and hormones,
and include an educational-only note. Export as MP4 and PNG.
```

## Recommended information to provide

- Title and topic
- Intended audience
- Ordered stages or raw source material
- Exact terminology, facts, metrics, and citations
- Main path and any feedback loops
- Preferred colors, branding, icons, and aspect ratio
- Static, animated, or interactive output
- Required export format

When the structure is not obvious, the skill first turns the supplied material into a concise production brief before rendering.

## Default design and animation

When no visual direction is supplied, use a portrait 4:5 layout, clear labels, small icons, restrained colors and directional arrows. For looping social visuals, use a light blueprint grid, navy text, teal/violet accents and a seamless 4–7 second cycle with labels visible throughout. Adjust for reading time and platform constraints. For a finite social video, use 1080×1350, 30 fps, and roughly 12–20 seconds when suitable.

## From idea to finished motion graphic

1. Confirm audience, destination, one takeaway and source facts.
2. Map the real workflow and exact labels into a structured diagram model.
3. Make a still preview and agree on layout and icons before rendering when approval is requested.
4. Animate the approved design with directional arrow pulses, active-step fades, and meaningful icon motion.
5. Export the requested format. Verify the loop flag, frame delays, last-to-first transition, phone readability, and file size for GIFs.
6. Deliver the final asset with a poster frame or editable source when useful. Publishing is separate.

See [Production workflow](references/production-workflow.md) for an end-to-end example and quality checklist.

## Implementation approach

Depending on the requested output, the skill can choose among:

- SVG or HTML for crisp static and interactive diagrams
- Diagram Design-inspired visual grammar for type selection, semantic styling, connector clarity, accessibility, and finite static-first motion
- Archify when available for typed architecture/workflow/sequence/data-flow/lifecycle specifications with deterministic validation and delivery
- React and [Remotion](https://github.com/remotion-dev/remotion) for programmatic video animation
- Mermaid-style structured input for workflow definition
- Raster image generation when exact editable text is not required

The workflow is informed by open-source projects including [Diagram Design](https://github.com/cathrynlavery/diagram-design), [Archify](https://github.com/tt-a1i/archify), [ai-archi](https://github.com/devganeshg/ai-archi), [Remotion](https://github.com/remotion-dev/remotion), [my_remotion](https://github.com/rutkat/my_remotion), and [flowchart.js](https://github.com/adrai/flowchart.js). Diagram Design is MIT-licensed; Archify has multiple license notices, so check the exact component and revision before using or redistributing its code. This repository incorporates general design and validation principles without vendoring upstream renderer code or icon assets.

## Repository structure

```text
.
├── SKILL.md              Skill behavior and production guidance
├── references/
│   ├── diagram-systems.md       Diagram grammar and validation contract
│   └── production-workflow.md   Still-first workflow and seamless GIF QA
└── agents/
    └── openai.yaml       Codex display metadata and default prompt
```

## Notes

- The skill does not treat an AI-generated raster image as sufficient when exact text or technical structure matters.
- Supplied medical content is presented for education and must not be framed as individualized diagnosis or treatment.
- External logos and icons should use official or appropriately licensed assets.

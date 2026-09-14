---
name: animated-technical-infographic
description: Create polished static or animated technical architecture, process, workflow, and data-flow infographics from user-provided topics and facts; use when the user wants an explainer diagram, animated infographic, system architecture visual, or LinkedIn-ready technical visual.
---

# Animated Technical Infographic

Create a technically accurate, readable visual—not merely a decorative AI-generated image. The user may provide a topic, facts, workflow, labels, brand colors, audience, and output format. Treat supplied terminology and numbers as source content and do not invent technical claims.

## Name and output

Use the user's terminology in the deliverable description: “technical process infographic,” “technical architecture infographic,” “animated workflow infographic,” or “animated data-flow diagram.” Clarify the file type in the handoff:

- PNG/JPEG: static poster or infographic image.
- MP4/WebM: animated infographic video.
- GIF: short looping animation, with lower visual quality and larger size.
- SVG/HTML: interactive or self-contained animated vector diagram.
- Lottie JSON: reusable web/app animation when requested.

If the user says “image” but asks for animation, produce an animated video plus a poster-frame PNG when feasible, and explain the distinction.

## Workflow

1. Extract the source content into stages, actors, inputs, transformations, outputs, feedback loops, and cross-cutting controls. For medical topics, preserve the user's evidence and add a visible “educational only” note when appropriate; never present an infographic as diagnosis or individualized medical advice.
2. Choose the visual grammar before styling: architecture for components and boundaries, workflow for actions and decisions, sequence for time-ordered calls, data flow for pipelines and lineage, or lifecycle for states and retries. Prefer one obvious main path and split an overview from detail when a single figure would exceed roughly 12 primary nodes.
3. Create a structured source of truth before rendering. Represent stable IDs, nodes/stages, relationships, labels, groups/boundaries, emphasis, and optional narrative steps in typed JSON or an equivalent inspectable model. Keep content separate from geometry and styling.
4. Build the visual as editable layers or components: background, title, cards, icons, labels, connectors, step markers, highlights, and feedback paths. Prefer SVG/vector assets so text remains sharp and components can animate independently. Use semantic design tokens instead of scattering literal colors through the artifact.
5. Choose the least complex production path that meets the request:
   - Static editorial diagram: self-contained HTML with inline SVG, using the visual grammar and quality gates distilled from Diagram Design.
   - Validated architecture/workflow/sequence/data-flow/lifecycle: use Archify when installed or available; author fresh typed input from the user's facts and accept only a passing validation/delivery result.
   - Animated diagram/video: validate the static structure first, then use React + Remotion for sequences, SVG path drawing, and moving data markers.
   - Interactive diagram: self-contained HTML/SVG with finite controls and optional Mermaid-derived topology.
   - Do not flatten the source before animation, and do not combine two layout engines inside one artifact.
6. Route connectors orthogonally with distinct attachment points, readable labels, and no hidden overlaps or transit through unrelated nodes. Use shape, line treatment, and text in addition to color. Draw connectors behind nodes and reserve strong accent styling for one or two focal elements.
7. Animate in narrative order: title reveal, stage/card entrances, connector draw-on, active-step emphasis, data-flow markers, result/response emphasis, then feedback and monitoring. Motion must preserve a complete static meaning, finish in a stable state, respect reduced-motion preferences, and avoid endless loops except for a single subtle decorative flow token.
8. Validate before delivery: check source/schema integrity, content fidelity, connector geometry, label clearance, accessibility, static/no-JavaScript behavior, reduced motion, export dimensions, and visual balance. Treat deterministic checks, browser behavior, and perceptual review as separate evidence; never claim a check that was not performed.

For the detailed routing and quality contract derived from Diagram Design and Archify, read [references/diagram-systems.md](references/diagram-systems.md) when producing a diagram artifact.

## Default visual direction

Unless the user specifies another style, use a portrait 4:5 composition suitable for LinkedIn (1080×1350), a warm off-white background, rounded cards, a restrained pastel enterprise palette, bold navy headings, numbered circular markers, thin dark connectors, and small relevant technology icons. Use subtle gradients and shadows only when they improve hierarchy. Keep body text concise and use a consistent type scale.

## Animation defaults

For a social video, default to 1080×1350, 30 fps, 12–20 seconds, H.264 MP4, with a static opening or closing frame. Use 0.3–0.8 second entrances, 1–2 seconds of reading time per major stage, and a visible moving dot or highlight for data flow. Provide a static PNG poster frame if the user may upload it as an image post.

## Content and quality rules

- Ask for missing information only when it changes the architecture or output materially; otherwise make a clearly stated reasonable assumption.
- Use exact user-provided wording for product names, medical terms, metrics, and citations. Flag conflicts or uncertain claims instead of silently correcting them.
- Keep each card focused on one job. Convert paragraphs into short bullets or labels.
- Make arrows unambiguous and distinguish the main path from feedback, governance, or monitoring paths.
- If external icons or logos are used, prefer official brand assets or neutral symbols and respect licensing.
- For accessibility, maintain contrast, avoid relying on color alone, and include a text summary or captions with the deliverable.

## Useful implementation references

The approach is informed by these open-source patterns; consult them only when implementing that mode:

- [ai-archi](https://github.com/devganeshg/ai-archi): plain-English and Mermaid-to-animated technical diagrams with SVG/HTML export.
- [Remotion](https://github.com/remotion-dev/remotion): React-based programmatic video rendering.
- [my_remotion](https://github.com/rutkat/my_remotion): beginner examples for animated charts and infographic scenes.
- [flowchart.js](https://github.com/adrai/flowchart.js): text-to-SVG flowcharts.
- [Diagram Design](https://github.com/cathrynlavery/diagram-design): visual-type selection, editorial design tokens, connector geometry, accessibility, and static-first finite motion.
- [Archify](https://github.com/tt-a1i/archify): typed diagram specifications, deterministic validation/delivery, grounded interaction, and multi-format export.

## User-facing prompt pattern

When the user supplies a new topic, turn it into a production brief before creating the artifact:

“Create a [static/animated] [technical architecture/process/data-flow] infographic about [topic] for [audience]. Show these stages: [ordered stages]. Use these exact labels and facts: [content]. Highlight [important path]. Use [style/brand] at [dimensions]. Export as [format], and include a poster-frame PNG if animated.”

If the user only supplies raw information, infer the stages and show the proposed structure briefly before rendering when the structure is non-obvious.

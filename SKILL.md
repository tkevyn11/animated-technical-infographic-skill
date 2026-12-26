---
name: animated-technical-infographic
description: Turn complex ideas, workflows, data flows, and system architectures into clear static diagrams or animated visual explainers. Use for a looping animated infographic, GIF, motion diagram, educational visual, LinkedIn graphic, or social-ready workflow explainer.
---

# Animated Infographic & Diagram Maker

Create a technically accurate, readable visual—not merely a decorative AI-generated image. The public-facing name is **Animated Infographic & Diagram Maker**; keep the existing skill identifier for compatibility. The user may provide a topic, facts, workflow, labels, brand colors, audience, and output format. Treat supplied terminology and numbers as source content and do not invent technical claims.

## Name and output

Use the user's terminology in the deliverable description: “technical process infographic,” “technical architecture infographic,” “animated workflow infographic,” or “animated data-flow diagram.” Clarify the file type in the handoff:

- PNG/JPEG: static poster or infographic image.
- MP4/WebM: animated infographic video.
- GIF: short looping animation, with lower visual quality and larger size.
- SVG/HTML: interactive or self-contained animated vector diagram.
- Lottie JSON: reusable web/app animation when requested.

If the user asks for an animated infographic image or a seamless GIF, deliver a real looping GIF by default, with a still or MP4 fallback only when useful. For a requested video, deliver MP4/WebM instead. Confirm the destination and format if the difference changes usability.

## Workflow

0. Establish the audience, destination, one main takeaway, exact format, and what the user has already approved. If a post caption is already locked, keep it unchanged. Ask only about decisions that materially change the design.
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
7. Make a readable still preview from the structured source before animating. Show the proposed layout and exact labels at phone width; iterate on labels, icons, hierarchy, and flow. When the user requests staged approval, lock the still before rendering motion; otherwise use the preview as an internal quality gate. Reopen approval only for material changes.
8. Choose a motion mode: static for documentation, finite reveal/step for teaching or a narrated video, or seamless loop for a short animated social graphic. Animate paths and icons in the actual narrative order. Keep the base diagram and all labels visible throughout a loop, use directional connector pulses and gentle active-step crossfades, and animate important icons only when their movement communicates meaning. The topology and text must remain stable.
9. Export and inspect the rendered file. For a seamless GIF verify the infinite repeat setting, requested dimensions, frame delays, total period, file size, first/last continuity, and readability at feed size. For finite videos or interactive artifacts verify playback and applicable reduced-motion/static behavior. Treat deterministic checks, browser behavior, and perceptual review as separate evidence; never claim an unchecked result.
10. Deliver the exact approved final asset and a concise description of the format and verified checks. Retain editable source when possible. Do not publish or change any external post without specific authorization; a visual approval alone is not publication approval.

Read [references/diagram-systems.md](references/diagram-systems.md) for visual grammar and routing, and [references/production-workflow.md](references/production-workflow.md) for staged review, export verification, and a worked seamless-loop example.

## Default visual direction

Unless the user specifies another style, use a portrait 4:5 composition suitable for LinkedIn (1080×1350), a warm off-white background, rounded cards, a restrained pastel enterprise palette, bold navy headings, numbered circular markers, thin dark connectors, and small relevant technology icons. Use subtle gradients and shadows only when they improve hierarchy. Keep body text concise and use a consistent type scale.

## Animation defaults

For a social looping infographic, default to a 4:5 composition with a light blueprint grid, dark navy text, restrained teal/violet accents, readable static labels, numbered cards, simple icons, and directional connectors. Aim for roughly 4–7 seconds (longer when needed for reading), infinitely repeated with no visible hard reset, blank fade, or end hold. A finite social video can use 1080×1350, 30 fps, 12–20 seconds, H.264 MP4 with a stable opening/closing frame. Adjust to the destination and actual content. Provide a still when useful; do not silently substitute formats.

## Content and quality rules

- Ask for missing information only when it changes the architecture or output materially; otherwise make a clearly stated reasonable assumption.
- Use exact user-provided wording for product names, medical terms, metrics, and citations. Flag conflicts or uncertain claims instead of silently correcting them.
- Keep each card focused on one job. Convert paragraphs into short bullets or labels.
- Make arrows unambiguous and distinguish the main path from feedback, governance, or monitoring paths.
- If external icons or logos are used, prefer official brand assets, properly licensed assets, or original neutral symbols; do not imply endorsement. Use a generic nodes-and-links graph when illustrating linked notes.
- Use only fictional, de-identified synthetic examples or explicitly cleared materials in public outputs. Do not include patient identifiers, live clinical dashboards, keys, account details, or private records. Verify any external dependencies before installation or execution and preserve their applicable licenses.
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

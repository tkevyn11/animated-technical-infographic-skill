# Diagram systems integration

Read this reference when creating the actual diagram or animation. It distills reusable decisions from [Diagram Design](https://github.com/cathrynlavery/diagram-design) and [Archify](https://github.com/tt-a1i/archify) without requiring either repository to be installed.

## Select one semantic grammar

Choose the grammar that carries the reader's main question:

| Question | Grammar |
|---|---|
| What components exist and how are boundaries crossed? | Architecture |
| What happens, branches, or hands off? | Workflow/process |
| Who calls whom, and in what order? | Sequence |
| Where does data originate, transform, persist, and leave? | Data flow |
| What states, waits, retries, and terminal outcomes exist? | Lifecycle |

Use one dominant grammar per figure. Split overview and detail instead of mixing several grammars into an unreadable poster. Start with one main path, short side branches, and no more than about 12 primary nodes unless the user explicitly requires a faithful dense view.

## Preserve an inspectable source of truth

Before layout, create typed JSON or an equivalent structured model containing stable IDs, labels, relationships, groups, boundaries, and narrative steps. The rendered SVG/HTML/video is a view of this model—not the only copy of the meaning.

- Preserve exact product names, protocols, medical terms, metrics, and citations.
- Keep semantic content separate from coordinates, colors, and animation timing.
- When converting Mermaid or another diagram source, extract topology and meaning, then author fresh layout and styling.
- Do not infer runtime impact, security guarantees, clinical conclusions, or relationships absent from the supplied evidence.

When Archify is available and the requested grammar is supported, use its matching schema and one example only for field shape. Validate after each meaningful candidate edit and run its delivery check for the final HTML. A failed command is not success. Apply only diagnosed repairs; stop and report unresolved diagnostics if two consecutive repair rounds do not improve the best error count.

## Editorial visual grammar

Use semantic tokens such as `paper`, `ink`, `muted`, `soft`, `rule`, `accent`, and `link`. A brand palette maps into these roles. Avoid using many unrelated colors.

- Reserve the accent for one or two focal elements.
- Prefer borders and whitespace over decorative shadows and glow.
- Vary node treatment by role; do not render every concept as an identical rounded box.
- Use sans-serif for human-readable names and monospace only for technical values such as ports, commands, identifiers, and URLs.
- Keep a consistent spacing grid and a restrained type scale.
- Place legends outside the active diagram area.

## Connector contract

- Use straight connectors only for aligned endpoints; otherwise use rounded orthogonal routes.
- Draw zones first, connectors second, and opaque nodes last so lines sit behind nodes.
- Give every relationship a distinct attachment point and traceable route.
- Do not allow connectors to overlap, share an ambiguous corridor, or pass behind unrelated nodes.
- If two routes must cross, bridge the less important route with a visible hop.
- Keep labels clear of strokes and nodes; use an opaque label mask when the connector passes behind the label.
- Preserve meaningful relationship labels. Shorten them only after trying spacing or routing repairs.

## Static-first motion

Motion explains a complete diagram and never supplies missing meaning. Choose one mode:

- `none`: complete stable figure; default for documentation and print.
- `reveal`: one finite autoplay ending at the complete figure.
- `step`: explicit previous/next/play controls for teaching or comparison.
- `loop`: one subtle decorative token on an already visible connector for interactive documentation.
- `social-loop`: a seamless repeating export (GIF or requested loopable video); directional connector pulses and crossfading highlight states, with optional meaningful icon motion. Use an explicit repeatable timeline and keep all labels visible. See [Production workflow](production-workflow.md).

Keep the source frame complete when JavaScript is unavailable, when printing, and when `prefers-reduced-motion` is enabled. Do not mutate topology, node dimensions, semantic text, or connector routes. Limit simultaneous entrances and avoid bounce, shake, excessive glow, random timing, or indefinite blinking. For `social-loop`, a restrained glow or a periodic decorative graph-node drift is appropriate when it communicates activity without changing the meaning; its links move with their nodes. Keep that decorative graph distinct from the actual data path.

For finite MP4/WebM, preserve these semantics when translating the validated diagram into Remotion: sequence semantic stages, animate decorative duplicate paths rather than removing base connectors, and end on a stable poster-quality frame. For a seamless social GIF, choose periodic motion such that the last-to-first transition looks like an ordinary adjacent frame; never introduce a pause, hard reset or fade-to-blank.

## Validation evidence

Verify four independent layers and report them separately:

1. **Content:** all supplied facts, labels, relationships, and caveats are represented without invention.
2. **Deterministic structure:** schema/source checks and geometry checks pass.
3. **Runtime behavior:** the HTML/video loads, controls work, reduced motion is respected, and exports have the requested dimensions.
4. **Perceptual review:** text is readable, hierarchy is obvious, arrows are traceable, and the composition is balanced at the target size.

Every SVG should include an accessible short title and one-sentence description. Do not claim perceptual inspection based only on a validator receipt.

## Upstream attribution

This integration adapts general workflow and design principles from:

- Diagram Design, copyright © 2025 Cathryn Lavery, MIT License.
- Archify, maintained by tt-a1i. Upstream has multiple license notices (including Apache-2.0 and MIT); consult the license of the exact component/revision before redistribution.

No upstream renderer code or bundled icon assets are included in this skill. If future versions vendor upstream code or assets, include the applicable license and third-party notices with the redistributed files.

# Visual explainer production workflow

Use this guide for mobile-friendly, professionally styled technical or educational visuals. It is a renderer-neutral workflow, not a bundled video renderer or a publishing agent.

## 1. Plan: real content first

- Identify the audience, one problem, one takeaway and destination. Translate jargon into a short concrete action while retaining necessary technical terms.
- Build a source model: stable node IDs, exact labels, actor roles, directed edges, optional step markers, visual groups and boundaries. For a data flow, distinguish inputs, storage, retrieval, review and answer. Do not invent a connection, adoption metric or safety guarantee.
- Select one dominant diagram grammar from [diagram-systems.md](diagram-systems.md).
- Use supplied or verified sources. For public demos create fictional/synthetic data from scratch. Never copy a live clinical record, private dashboard, or identifying content into an example. Educational materials require qualified human verification and are not individualized clinical advice.
- If another artifact (for example a caption) is already approved, do not rewrite it during visual iteration.

## 2. Design the still

1. Propose a short storyboard: what the viewer sees, what each arrow represents, what will move, and whether a side graphic is explanatory rather than part of the workflow.
2. Lock the on-image copy as short accurate labels. Set a platform-appropriate aspect ratio (4:5 is a social-feed starting point), safe margins, contrast and readable type.
3. Compose a complete poster: title, cards, restrained accents, simple role-specific line icons and visibly directed connectors. Prefer editable SVG/HTML layers or programmatic vector components; use raster assets selectively.
4. Check the static frame at phone width and at full resolution. Verify no clipped words, arrow crossings or confusing labels. Use originals or cleared logos/icons; a recognizable generic motif does not imply endorsement.
5. Show the still for review when requested. Apply targeted edits to the affected elements, preserve all approved content, and lock the design before motion. If the interaction is a one-shot request, make and inspect the still internally first.

## 3. Animate with semantic intent

Choose the simplest capable renderer (e.g. local SVG/HTML, direct frame rendering, or Remotion). Only use an upstream renderer when available and appropriate, and report whether it was actually run. Inspect third-party dependencies before executing them; don't install or run remote scripts automatically.

### Seamless social loop

- Keep the complete diagram visible through every frame. Flow pulses travel along the arrow in the correct direction; the base connector stays visible. Gently crossfade active-step emphasis.
- Use icon motion to clarify individual actions: an assistant typing pulse, an active storage light, or a subtle graph of linked notes with nodes drifting and edges following. Do not imply decorative motion is a new data-transfer path.
- Use a periodic timeline. If the cycle duration is T, evaluate animated properties with phase (time modulo T)/T and design smooth periodic transitions. Render frames at t = i*T/N for i=0...N-1 (omit the duplicate terminal frame). Offset sequential highlights and pulses cyclically; fade pulses as they enter/leave their connector. Ensure first-to-last and last-to-first movement is continuous and comparable to ordinary frame changes.
- A roughly four-second cycle suits a small simple process. A multi-stage or bidirectional exchange can use roughly seven seconds or longer; reading time takes priority. No fade to blank, end hold, hard reset, rapidly flashing text, or progress bar that visibly jumps.
- Export an actual animated GIF with infinite repetition (loop metadata 0 in common GIF encoders). For finite video use a stable poster-quality final frame; for interactive HTML honor reduced motion and retain a complete static fallback. GIF itself cannot react to reduced-motion preferences, so provide a still alternative when useful.

## 4. Verification before delivery

Inspect actual exported files rather than relying on a tool's success log. Record checks and unresolved limitations separately.

| Check | Evidence |
| --- | --- |
| Content | Labels, arrows, actor responsibilities and examples agree with source facts; no sensitive information. |
| Static structure | All nodes/labels fit, connector routes are traceable, no ambiguous overlaps; contrast and typography work at target size. |
| Motion | Play the output, or inspect multiple frames across every beat plus the seam. Confirm direction and icon-to-edge synchronization. |
| Loop | Decode GIF metadata: repeat indefinitely, delays are positive, expected frame count/total duration and dimensions. Compare the last-to-first change to representative adjacent frames; do not rely on equal first/last images alone. |
| Export | Check correct file type, aspect ratio, dimensions, file size, duration and platform compatibility. If the intended site flattens or rejects the media, explain rather than silently substituting it. |
| Review | Show the exact final artifact when approval is requested and retain its version or filename; don't publish from design approval alone. |

If any check is unavailable or fails, describe that and fix what can be safely resolved prior to delivery. Do not claim a native renderer, device, or platform was verified unless it actually was.

## Worked example: AI-assisted note retrieval

Fictional demonstration: a user needs a previously saved note for a presentation. The original note is in a local Markdown library with an indexed search facility.

- **Asked question** → **AI assistant** → **Read-only MCP** → **Local wiki search index**.
- Retrieve the relevant original note back through the interface to the assistant; the assistant reviews the returned content, then answers with the source. Keep the actual icons and flow paths consistent; no implication that the assistant edits the original note.
- A separate knowledge-graph icon represents relationships among notes. Its nodes and edges can move together rhythmically, but the icon is not the retrieval engine. Show the actual search path explicitly.
- In the still preview keep labels visible and choose a readable layout. After approval, animate arrow pulses, a subtle assistant activity cue, and coordinated graph links. Use a seamless approximately seven-second cycle when legibility permits.

## Handoff

Deliver the requested file, a concise description of what moves, and the checks performed. Keep editable components/model where feasible so later revisions do not require regenerating the entire graphic. For social publishing, require separate authorization, confirm the final media and destination, and distinguish an accepted upload from verified live playback.

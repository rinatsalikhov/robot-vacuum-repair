# Robot Vacuum Repair — AI-Assisted Reverse Engineering

Two robot vacuums (a major-brand model) broke down with the same root cause:
a small plastic part inside the cleaning unit cracked. Original spare parts
were not available in my region, so I fixed both — with AI assistance at
every step. Both vacuums are reassembled and working normally.

## Vacuum #1 — ready-made part found

- AI-assisted analysis of the spare-parts market: what exists, what fits,
  which sellers ship to my location.
- A ready-made replacement gear model was found and 3D-printed. Done.

## Vacuum #2 — no part existed: modeled from scratch

No ready-made replacement existed anywhere, so I designed the part myself —
with zero prior 3D/CAD experience.

### 1. Spec on paper

Spec-driven development, old school — but designed for AI from the start.
Instead of a textual measurement list, the spec was deliberately created in
a photo-based form: drawn on squared paper — dimensions, fits, the mounting
hole — and photographed together with the broken part. The 5 mm grid pitch
serves as a built-in scale reference, letting the AI derive and cross-check
dimensions directly from the photo.

![Hand-drawn spec with the broken part](img/spec1.jpg)

### 2. Studying the original

The neighboring gear survived intact — its photo provided the mating
geometry (flange shape, wall thicknesses) and the reference for the square
drive socket. The AI used this photo to compute the tooth geometry of the
worn section of the broken gear with standard gear formulas; I manually
reviewed those formulas and the intermediate results — in the generated
artifact files and text notes — before trusting the numbers.

![Neighboring gear with the square drive socket](img/spec3_neighbour.jpg)

Side view of the broken gear — how far the teeth were worn away:

![Worn gear, side view](img/spec2.jpg)

### 3. AI-assisted modeling

The paper spec and the photos were analyzed with LLM-powered assistants:
cross-checking dimensions from the photos against the hand-drawn spec,
flagging inconsistencies, and generating the parametric model step by step.
The result — a printable STL, built entirely from measurements and photo
analysis.

![Render of the designed model](img/result_render.jpg)

### 4. Print & install

The finished gear, ready for installation — print artifacts trimmed before
installing, as usual for FDM prints:

![The finished printed gear](img/result_real.jpg)

The printed part fit on the first revision. The vacuum is back in service.

## What this demonstrates

- Spec-driven development (SDD) applied outside software: spec → analysis →
  build → verify
- AI-assisted engineering: LLM image analysis as a measurement/design tool
- Shipping a working result in a domain where I had no prior experience

## Note

This repository documents the repair process only — no 3D models are
distributed here. All trademarks belong to their respective owners.

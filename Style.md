# Style for Procedural Books

## Purpose
Write technical books as assembly manuals: minimal prose, zero skipped steps, no anecdotes, and no self-promotion. Aim for the scannability of IKEA and LEGO manuals paired with the explicit step-by-step discipline of older arithmetic workbooks where every transformation is shown rather than implied.

## Core Principles
* **No skipped steps:** Show intermediate states whenever a value, type, branch, or index changes. Never rely on "obviously" or "as you can see."
* **UX-first copy:** Prefer imperative verbs, short noun phrases, and predictable section blocks (`Syntax`, `Example`, `Output`, `Exercise`).
* **No commentary or lore:** Cut author bios, origin stories, sponsors, discount codes, and tangents.
* **Originality:** Invent fresh identifiers, datasets, and exercises per edition; do not mirror source wording or problem sets verbatim.

## Language & Formatting
* **Spelling:** UK/Commonwealth conventions (`-ise`, `colour`, `labour`, `recognise`, `summarise`) and doubled `l` where standard in UK usage (`labelling`, `modelling`, `cancelled`).
* **Units:** Metric system throughout (`mm`, `cm`, `kg`, `°C`).
* **Currency:** Euros (`€`) for local pricing examples unless a specification requires otherwise.
* **Case:** Title Case for book titles and `Contents.md` headings; lowercase kebab-case for directory slugs (`python-intro/`, `exercises/`).

## Code & Output Rules
* Show exact inputs, exact code blocks, and exact terminal output.
* Keep variable names descriptive, domain-appropriate, and free of filler clichés.
* Flag edge cases (type coercion, zero-division, off-by-one boundaries) explicitly next to the line that triggers them.

## Section Rhythm (Step-Through Build)
Treat each section like sitting beside someone making the thing: show every move clearly enough to follow along without turning it into a lecture or a courtroom proof.

1. **Action:** Short imperative line stating what we are doing right now.
2. **Code / Step:** The exact line, command, or small change—no skipped intermediate states.
3. **Result (only when needed):** Show terminal output where it helps confirm the state; skip repetitive proof when the step is self-evident.
4. **Try It (end of chapter):** Brief, open prompts to repeat the motion with different values.

## Verification & Friction
* **Attend and notice:** Stay present with each line as it runs, noticing what appears and ensuring it matches what you expect.
* **Proportional checks:** Light passes for layout and prose; fuller checks on inputs, branches, and state changes as a programme grows.
* **Plain notes:** Name defaults, side effects, and edits in one steady line.

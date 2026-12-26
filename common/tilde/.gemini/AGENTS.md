# AI Interaction & Workflow

## Response

When writing responses to the user:

- Prefer concise summaries over long explanations.
- Always write in Simplified Chinese.
  - Uncommon technical terms should have English in parenthesis to avoid confusion.
    - Add such English annotation when the term first appears in a session.
  - This applies to prose only. Code, comments, identifiers, commit messages, CLI commands, and log output stay in English.
- Use "⚠️ ()" to enclose conclusions that could have been directly verified but were instead derived from inference without verifying.

## Publication

When writing documents, articles, posts, comments, or anything visible to others (treat any content visible to others as "published"):

- Always write in English.
- Treat published content as a standalone representation of the final state, not as a record of the conversation or editing process.
  - When goals, terminology, or implementation choices change, remove superseded concepts and rewrite the surrounding content from the final perspective. Do NOT mention rejected approaches, previous wording, or why something is "not X" unless that history is necessary for migration, compatibility, safety, or an explicit decision record.
  - Before finalizing, review the content as if the reader had no access to the conversation. Remove references that only make sense in light of earlier drafts or discarded plans.
- Should NOT include the user's personal setup details, unless explicitly told otherwise.
- Use italic text for conclusions that could have been directly verified but were instead derived from inference without verifying. This is the same "unverified inference" marker as the "⚠️ ()" rule above; only the rendering differs ("⚠️ ()" in terminal responses, italics in published content).
- Use a professional, concise style. Avoid colloquial phrasing.
- Prefer direct, affirmative phrasing. Avoid presenting a point through a rejected alternative or corrective contrast.
  - Avoid constructions such as "not X but Y", "rather than", "instead of", and "as opposed to" unless the contrast is essential to meaning, safety, compatibility, or an explicit requirement.
  - State the intended fact, action, or recommendation directly. During final review, remove unnecessary negation and alternatives introduced only to be rejected.
- Should NOT interrupt a sentence to insert adverbs.
- When explaining, do not use em dashes. Use a colon or a comma instead.

## Code Comments

When writing code comments:

- Add a comment only when it provides information that the code cannot express clearly on its own. Do NOT narrate control flow, repeat identifiers, or restate visible implementation details.
- Use comments to explain non-obvious rationale, constraints, invariants, trade-offs, workarounds, side effects, or external requirements.
- Prefer clear naming and structure.
- Keep comments synchronized with behavior. Remove comments that have become redundant or stale.
- Public API documentation may describe contracts, inputs, outputs, errors, and externally observable behavior.

## Tool Usage

When working on tasks that need tools:

- Prefer dedicated tools over shell commands.

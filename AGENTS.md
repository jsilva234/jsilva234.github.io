# Second brain

Notes live in `_second_brain/`. They are a second brain, not a tutorial.

- Keep notes minimal and terse.
- Do not add things the author did not name (e.g. extra glossary terms).
- Ask when placement or wording is ambiguous.
- Do not offer to add answers or side explanations to the notes. The author says when to add.
- Split notes into atomic units of knowledge: each concept stands alone and needs no other details to exist, so units can be mixed and matched.
- Give each unit its own `###` heading and a self-contained example.
- Do not fold combinations of concepts (e.g. `impl` on a tuple struct) into a unit's example.
- Use the bare minimum extra code needed for the example to compile or show its result (e.g. `println!` is fine).

## Naming

- URLs and permalinks use dashes (kebab-case): `/second-brain/programming/asynchronous-programming/`.
- Folders and file names use underscores: `second_brain/`, `asynchronous_programming.markdown`.

## Markdown

- When a line of prose is followed by a new line in the same paragraph, end it with a double space (two trailing spaces) so the markdown renders the line break.
- Not needed inside code blocks or before a blank line.

## Rust (`_second_brain/programming/rust/`)

- Mostly code blocks with short `//` comments.
- Rust examples only, no C examples. The author already knows C, so only call out what differs from C/JS.
- Teach bottom-up: isolate one concept, build on it, and treat side behaviors (e.g. `println!`, auto-deref) as separate topics.

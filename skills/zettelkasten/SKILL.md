---
name: zettelkasten
description: "Use when creating, updating, or researching notes ('zettel') in my zettelkasten."
---

# Zettelkasten

An Obsidian vault of atomic, densely interlinked notes ('zettel') on Bayesian deep learning research. Zettel are short (think post-it note), connected with `[[wikilinks]]` and arranged spatially on (JSON) `.canvas` maps.

## Locations

- Zettelkasten root: `~/Projects/research/zettelkasten`.
- Your write area is `~/Projects/research/zettelkasten/Actions`.
Treat all other contents as read-only unless *explicitly* asked not to.

### Actions

- The only folder you may write to, create, rename, or delete files in.
- Put every note you generate here - drafts from a conversation, summaries of your work, whatever.
- These are called actions because each zettel corresponds to one (or more) actions I need to take - mostly reviewing and understanding, but it can be anything!

### Canvases

- Used by me to organize zettel spatially.
- A canvas is JSON, so easy to parse and read.

### Papers

- A filename in `~/Projects/zettelkasten/Papers` corresponds to a specific paper. (The PDF is typically saved on disk.)
- The filename is the paper's BibTeX citekey, e.g. `daxFlowMatchingScalable2023.md`.
- These typically summarize the paper's core contribution, method, and my thoughts on them. 

## Tags

I use the following action tags across all zettel and canvases:

```txt
#open/todo            # denotes some general task
#open/to-show         # I want to prove some relationship myself,
#open/question        # have an open question,
#open/further-reading # want or need to read a source,
#open/flashcard       # or create an Anki flashcard.
```

I also use tags for projects, structured like `#project/name-of-the-project`.

---
version: 1
id: "eval-skill-compare"
name: "Compare skill versions"
description: "Check whether recent skill edits help, using a native skill-version experiment."
schedule:
  kind: manual
---

Use the compare skill to create a native skill-version experiment for a project skill (its last committed Git version vs the working copy), save it as `*.experiment.yaml`, and offer to run it with the normal run approval. If the skill is not in a Git repository, say a before/after comparison isn't possible.

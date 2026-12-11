# References and elements — TECH

> One of the core components of Bananas Studio, split out of the project-wide [TECH.md](../../../TECH.md) on 2026-12-11. Nothing here is built. The idea behind it: [IDEA.md](IDEA.md). All components: [overview](../README.md).

Rows marked **Decided** are settled; **Proposed** rows are recommendations that have not been confirmed. Spike numbers count across the whole project; the [overview](../README.md) says where each one lives.

## Which tech for what

### User interface

| For | Tech | Status | Why |
|---|---|---|---|
| References panel, drag and drop from the file system | Tauri drag-and-drop events, which deliver file paths | Proposed | Dropped files are copied into the project |

### Project and data

| For | Tech | Status | Why |
|---|---|---|---|
| Elements and references | Element records in `project.json`; reference files in `references/`, every version kept and named by content hash. Per project only, no shared library | Decided (per project), Proposed (storage) | Old results keep pointing at the version they were made with |
| Out-of-date marking | Each generated asset stores the element ids and reference hashes it used; a mismatch with the current hashes marks it out of date. Regeneration is offered, never started automatically | Decided (behaviour), Proposed (mechanism) | Falls out of the lineage record, no separate bookkeeping |

### CLI and MCP

| For | Tech | Status | Why |
|---|---|---|---|
| References | Commands to list, create and update elements and attach references; generation commands take a list of element ids | Proposed | Agents manage consistency the same way people do |

### AI providers

| For | Tech | Status | Why |
|---|---|---|---|
| Finding a generation's elements | Explicit ids or `@name` mentions, plus matching of element names and alternative names in the prompt text; matches are shown before the job runs | Decided (both ways), Proposed (matching) | The product has no language model, so detection is plain name matching |
| Reference limits | The per-model capability table also holds the maximum number of reference images; primary references are sent first | Proposed | Limits differ per model |

## Spikes

- Spike 6. **Reference fidelity.** Find how many reference images Nano Banana 3 accepts and how well one character and one product hold across ten images; check which Higgsfield models accept references over the API.

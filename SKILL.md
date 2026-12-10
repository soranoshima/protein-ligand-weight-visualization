---
name: protein-ligand-weight-visualization
description: Visualize a protein-ligand complex with user-supplied residue-level numeric values mapped to protein colors, ligand-centered views, and optional contact annotations. Use for attention, experimental scores, mutation effects, or other supplied per-residue values; this skill does not calculate those values.
---

# Protein-Ligand Weight Visualization

Produce a reproducible structural view of a protein-ligand complex and, when supplied, map arbitrary numeric values onto protein residues. Values may come from attention, experiments, mutation scans, model scores, or user-defined measurements. Treat them as plotting inputs; do not assume they have the same meaning or scale.

## Inputs and decisions

Identify the available inputs before preparing structures:

- Protein structure (PDB or mmCIF), with the intended chain if known.
- Ligand structure or a protein-ligand complex containing the intended pose.
- Optional residue-value table and its identifier scheme.
- Requested outputs, palette, view, and contact annotations.

If a ligand pose is already supplied, preserve and visualize it; do not redock by default. If no pose is available, explain the options and obtain authorization before running docking or another pose-prediction method. Label predicted poses as predictions and record the method. Never imply that docking establishes experimental binding.

If chain, ligand identity, residue numbering, value-column meaning, or structure correspondence is ambiguous, ask a focused question or present the plausible mappings. Do not silently guess.

## Structure and residue mapping

1. Preserve source files and write derived files to a separate output directory.
2. Resolve each value to a specific chain, residue number, and insertion code. Account for PDB/mmCIF numbering and any sequence offsets explicitly.
3. Report unmatched, duplicate, nonnumeric, and missing entries. Do not turn missing values into zero unless requested.
4. Keep the selected protein chain and ligand pose in the exported complex. Avoid unrelated chains unless they are required to preserve the requested biological assembly or the user asks for them.
5. Record any removed atoms, alternate locations, waters, ions, or residues that affect the displayed/exported structure.

## Value mapping and color

- Map the supplied numeric values to a continuous, ordered color scale; larger values must map to the stronger/darker end of the chosen scale unless the user requests the reverse.
- State the observed range and any normalization, clipping, or transformation. Prefer the raw values and a documented linear mapping unless a different mapping is requested or necessary for visibility.
- Use one consistent color per residue on the protein surface. Keep residues without values visually distinct and do not let their original B-factors influence the value scale.
- Preserve the original values in a sidecar mapping table; do not overwrite source structures.
- Choose a readable palette with adequate contrast between the protein, weighted residues, and ligand. Do not assume that all scientific values should use a red palette.

## PyMOL rendering

Use PyMOL when available. Generate and save the actual `.pml` or Python script used for rendering so the figure can be reproduced. Adapt selections to the verified chain and residue mapping rather than relying on hard-coded residue numbers.

The view should normally:

- Show the protein as a surface and the ligand clearly in the binding site.
- Center and orient the view on the ligand and weighted pocket while retaining enough context to identify the pocket.
- Show weighted residues by surface color. Add sticks only if requested; otherwise keep the residue representation as surface.
- Optionally show geometric proximity/contact dashes between ligand atoms and nearby residues. State the cutoff and describe these as distance-based contacts, not confirmed hydrogen bonds or energetic interactions.
- Avoid overlapping labels and ensure the ligand is not hidden by the protein surface. Use clipping/depth settings that keep the ligand and pocket in focus.

Do not invent or hard-code a color value for an unmapped residue. Do not label contacts as hydrogen bonds, salt bridges, or other chemical interactions based on distance alone; use a chemically aware analysis if those labels are requested.

## Outputs and checks

Use a separate case-specific output directory. Provide the relevant subset of:

- PyMOL rendering script (`.pml` or `.py`).
- PyMOL session (`.pse`) when supported.
- Image (`.png` or another requested format).
- Protein-ligand complex PDB retaining both the selected protein chain and ligand pose.
- Optional isolated receptor and ligand files for downstream tools.
- Residue-value mapping table and a short manifest.

Before reporting completion, verify that the selected chain and ligand are present, the ligand pose was not unintentionally changed, weighted residues map to the intended identifiers, missing values are handled explicitly, and the exported image/session/structure files exist. Summarize the ligand source, chain, value range and mapping, contact cutoff if used, and whether docking or pose prediction was performed.

## Scope boundaries

This skill visualizes structures and supplied residue-level values. It does not calculate the supplied values or infer biological importance from them. Use an analysis workflow when the request is to calculate or validate those values.

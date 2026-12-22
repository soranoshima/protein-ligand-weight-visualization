---
name: protein-ligand-weight-visualization
description: Visualize protein-ligand structures with three residue-coloring modes: weight, surface polarity, and paired residues. Use for attention or other supplied residue scores, residue hydropathy/polarity views, or a supplied one-to-one residue-pair table such as QUBO matches; this skill does not calculate scores or pairings.
---

# Protein-Ligand Weight Visualization

Produce a reproducible structural view of one or more protein-ligand complexes and apply one explicitly selected residue-coloring mode. The three supported modes are **weight**, **surface polarity**, and **pairing**. Treat all supplied values and pair assignments as plotting inputs; do not calculate them or infer biological meaning from color alone.

## Inputs and decisions

Identify the available inputs before preparing structures:

- Protein structure (PDB or mmCIF), with the intended chain if known.
- Ligand structure or a protein-ligand complex containing the intended pose.
- Optional residue-value table and its identifier scheme.
- Optional residue-pair table for `pairing` mode, with both residues identified by chain, residue name, residue number, and insertion code when present.
- Requested coloring mode: `weight`, `surface_polarity`, or `pairing`.
- Requested outputs, palette, and view.

If a ligand pose is already supplied, preserve and visualize it; do not redock by default. If no pose is available, explain the options and obtain authorization before running docking or another pose-prediction method. Label predicted poses as predictions and record the method. Never imply that docking establishes experimental binding.

If chain, ligand identity, residue numbering, value-column meaning, structure correspondence, or pair endpoints are ambiguous, ask a focused question or present the plausible mappings. Do not silently guess.

## Structure and residue mapping

1. Preserve source files and write derived files to a separate output directory.
2. Resolve each value and pair endpoint to a specific chain, residue number, and insertion code. Account for PDB/mmCIF numbering and any sequence offsets explicitly.
3. Report unmatched, duplicate, nonnumeric, missing, and unpaired entries. Do not turn missing values into zero unless requested.
4. Keep the selected protein chain and ligand pose in the exported complex. Avoid unrelated chains unless they are required to preserve the requested biological assembly or the user asks for them.
5. Record any removed atoms, alternate locations, waters, ions, or residues that affect the displayed/exported structure.

## Three coloring modes

- **Weight mode:** Map supplied numeric values to a continuous ordered scale. The default display is pale red to deep red, with larger values darker. State the observed range and any normalization or clipping.
- **Surface polarity mode:** Color the protein surface from blue (polar/charged) through a light midpoint to red (hydrophobic), using a documented residue hydropathy scale such as Kyte-Doolittle. This is a residue-composition surface property, not model attention and not electrostatic potential.
- **Pairing mode:** Read a supplied pair table and assign one shared color to both residues in each pair. Different pair rows must use different colors. Residues absent from the pair table remain light gray or otherwise visibly unpaired. Never use pairing colors to imply chemical interaction or residue similarity.

Use one consistent color per residue on the protein surface. Keep residues without values or pair assignments visibly distinct and do not let original B-factors influence the selected scale. Include a legend that names the active mode and its color semantics; do not reuse a weight legend for polarity or pairing mode.

## PyMOL rendering

Use PyMOL when available. Generate and save the actual `.pml` or Python script used for rendering so the figure can be reproduced. Adapt selections to the verified chain and residue mapping rather than relying on hard-coded residue numbers.

The view should normally:

- Show the protein as a surface and the ligand clearly in the binding site.
- Center and orient the view on the ligand and colored pocket while retaining enough context to identify the pocket.
- Show residues according to the active mode by surface color. Add sticks only if requested; otherwise keep the residue representation as surface.
- Do not add residue-ligand lines by default. If a user separately requests interaction lines, require a chemically annotated interaction source and identify its provenance; geometric distance alone must be labeled as contact distance, not as a chemical interaction.
- Avoid overlapping labels and ensure the ligand is not hidden by the protein surface. Use clipping/depth settings that keep the ligand and pocket in focus.

Do not invent or hard-code a color value for an unmapped residue. Do not label contacts as hydrogen bonds, salt bridges, or other chemical interactions based on distance alone; use a chemically aware analysis if those labels are requested.

## Outputs and checks

Use a separate case-specific output directory. Provide the relevant subset of:

- PyMOL rendering script (`.pml` or `.py`).
- PyMOL session (`.pse`) when supported.
- Image (`.png` or another requested format).
- Protein-ligand complex PDB retaining both the selected protein chain and ligand pose.
- Optional isolated receptor and ligand files for downstream tools.
- Residue-value or pair mapping table and a short manifest.

Before reporting completion, verify that the selected chain and ligand are present, the ligand pose was not unintentionally changed, residue identifiers map uniquely, missing values and unpaired residues are handled explicitly, the active mode and legend match the rendered colors, and the exported image/session/structure files exist. For pairing mode, verify that every pair endpoint maps to exactly one residue and that both endpoints of each pair share the same color. Summarize the ligand source, chain, active mode, value or pair mapping, and whether docking or pose prediction was performed.

## Scope boundaries

This skill visualizes structures and supplied residue-level values or pair assignments. It does not calculate the supplied values, solve QUBO problems, infer residue correspondences, or infer biological importance from colors.
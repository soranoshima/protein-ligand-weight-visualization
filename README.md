# Protein-Ligand Weight Visualization

This repository packages one Agent Skill in the open [Agent Skills `SKILL.md` format](https://agentskills.io/specification). The skill is identified by the YAML frontmatter at the top of the root-level `SKILL.md`.

A reusable Codex Skill for visualizing protein-ligand structures with three residue-coloring schemes: model **weight**, protein **surface polarity**, and residue **pairing**. It accepts user-supplied values or pair assignments and does not calculate them.

## Three coloring schemes

- **Weight:** pale-to-deep red for a supplied numeric residue score, with larger values darker by default. Report the observed range and normalization.
- **Surface polarity:** blue for polar/charged residues, a light midpoint, and red for hydrophobic residues using a documented residue hydropathy scale such as Kyte-Doolittle. This is not electrostatic potential.
- **Pairing:** the two residues in each supplied pair receive the same color; different pairs receive different colors and unpaired residues remain light gray. This represents a supplied correspondence, such as a QUBO match, not a chemical interaction.

## What it does

- Maps numeric values and pair endpoints to explicitly identified chain/residue/insertion-code records.
- Produces reproducible PyMOL visualization instructions or scripts for the supplied structures.
- Keeps a supplied ligand pose unchanged by default.
- Can export a protein-ligand complex PDB and a PyMOL session/image when requested and supported by the environment.
- Does not draw residue-ligand interaction lines by default. Geometric distance alone is not treated as a chemical interaction.

Docking is not the default. If no ligand pose is provided, the Skill asks whether a pose should be predicted or docked. Predicted poses are labeled as predictions, not experimental structures.

## Install

Copy this repository folder into the Codex skills directory, for example:

```text
$CODEX_HOME/skills/protein-ligand-weight-visualization/
```

The folder must contain `SKILL.md`. Restart or refresh the Codex session if the new Skill does not appear in skill discovery.

## Typical requests

Weight mode:

```text
Visualize this protein-ligand complex in weight mode. Color the protein surface by the values in residue_scores.csv, using chain A and the residue identifiers as written in the CSV. Keep the ligand in its supplied pose and export a PyMOL session, PNG, and complex PDB.
```

Surface polarity mode:

```text
Visualize this protein-ligand complex in surface_polarity mode. Color polar or charged residues blue and hydrophobic residues red using a documented residue hydropathy scale. Keep the ligand in its supplied pose.
```

Pairing mode:

```text
Visualize these two protein-ligand pockets in pairing mode using pairs.csv. Give the two residues on each row the same color, use different colors for different rows, and leave unpaired residues light gray.
```

A pair table may look like:

```text
A:HIS96,B:HIS96
A:SER29,B:SER29
A:PRO30,B:PRO30
A:HIS94,B:HIS94
```

The Skill must report unmatched or ambiguous residues and pair endpoints rather than guessing.

## Scope

This repository contains a general visualization Skill. It renders supplied structures, residue-level values, and residue-pair assignments but does not calculate values, solve QUBO problems, infer pairings, or claim biological significance from colors.
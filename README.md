# Protein-Ligand Weight Visualization

This repository packages one Agent Skill in the open [Agent Skills `SKILL.md` format](https://agentskills.io/specification). The skill is identified by the YAML frontmatter at the top of the root-level `SKILL.md`; its `name` matches the skill directory/repository name, and its `description` tells compatible agents when to use it.

A reusable Codex Skill for visualizing protein-ligand structures with optional residue-level values mapped onto the protein surface. The values can come from attention, experiments, mutational effects, model scores, or another user-supplied source.

## What it does

- Maps numeric values to explicitly identified chain/residue/insertion-code records.
- Produces reproducible PyMOL visualization instructions or scripts for the supplied structures.
- Shows the ligand in its supplied pose, with optional distance-based contact annotations.
- Can export a protein-ligand complex PDB and a PyMOL session/image when requested and supported by the environment.

Docking is not the default. If no ligand pose is provided, the Skill asks whether a pose should be predicted or docked. Predicted poses are labeled as predictions, not experimental structures.

## Install

Copy this repository folder into the Codex skills directory, for example:

```text
$CODEX_HOME/skills/protein-ligand-weight-visualization/
```

The folder must contain `SKILL.md`. Restart or refresh the Codex session if the new Skill does not appear in skill discovery.

## Typical request

```text
Visualize this protein-ligand complex. Color the protein surface by the values in residue_scores.csv, using chain A and the residue identifiers as written in the CSV. Keep the ligand in its supplied pose, show nearby distance contacts within 4.0 angstroms, and export a PyMOL session, PNG, and complex PDB.
```

Provide the structure file(s), value table, and any chain/ligand identifiers needed to resolve mapping. The Skill should report unmatched or ambiguous residues rather than guessing.

## Scope

This repository contains a general visualization Skill. It renders supplied structures and residue-level values but does not calculate the values. It is not coupled to a particular protein, ligand, dataset, or research project.

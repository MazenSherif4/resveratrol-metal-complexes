[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24605903.svg)](https://doi.org/10.5281/zenodo.24605903)

# Resveratrol hemisuccinate Zn(II) and Cu(II) complexes — *in silico* companion

Computational materials supporting:

> Haiba N. S., Osman H. A., Refaat M., Kenawy M. Y., Nasr S. A., Sobhy A. A., **Sherif M.**,
> Salem N. M. H., Khattab S. N., Ghareeb D. A.
> **Green synthesis and metal-dependent bioactivity of resveratrol hemisuccinate Zn(II) and Cu(II) complexes.**
> *RSC Advances*, 2026. [doi:10.1039/D6RA08479F](https://doi.org/10.1039/D6RA08479F)

This repository holds the molecular docking protocol, input structures and scoring output behind the
*in silico* section of that paper, so the computational results can be inspected and repeated.

## Compounds

| Code | Compound |
| --- | --- |
| RES | Resveratrol |
| H₃L | Resveratrol hemisuccinate (free ligand) |
| Zn–L | [Zn(HL)(H₂O)₂] complex |
| Cu–L | Cu(II) complex of the hemisuccinate ligand |

## Repository layout

```
ligands/      prepared structures for RES, H3L, Zn-L, Cu-L
receptors/    prepared target structures and co-crystallised ligands
config/       search-box definitions, one per target
results/      per-compound scores, best poses, interaction figures
notebooks/    reproducible docking notebook (Colab-ready)
```

## Protocol

Docking was performed with **GNINA**, which combines Vina-style Monte Carlo sampling with
convolutional neural-network rescoring. For every target, the co-crystallised ligand was redocked
first; the resulting RMSD against the experimental pose is the control that validates the box and
sampling settings before the test compounds were docked.

## Interpreting the metal complexes

Scores for the metal complexes should be read with an explicit caveat. Standard docking scoring
functions treat the receptor as rigid and are not parameterised for coordination chemistry at
transition-metal centres. A complex may therefore score lower than its free ligand while showing
stronger measured bioactivity. Where the computational ranking and the experimental ranking disagree
in this dataset, the experimental result governs the conclusion and the limitation is stated rather
than smoothed over — see the paper's discussion.

This is a known limitation of static docking, not a property of these compounds. Rescoring,
metal-aware parameterisation or molecular dynamics would be the appropriate follow-up.

## Reproducing

1. Install GNINA (v1.3) or open the notebook in `notebooks/` on Colab.
2. Redock each co-ligand using the matching `config/` box; confirm pose recovery.
3. Dock RES, H₃L, Zn–L and Cu–L and compare against `results/`.
4. Record the GNINA version and random seed with any score you report.

## Citation

Cite the paper above for the science. `CITATION.cff` in this repository lets GitHub generate the
reference directly.

## Licence

Code and documentation: MIT (see `LICENSE`). Structural data from the PDB remains subject to the
PDB's terms of use.

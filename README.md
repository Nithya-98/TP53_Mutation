# Where do disease mutations sit on the p53 protein?

TP53 missense mutations from ClinVar, mapped on the 3D structure of p53 bound to DNA.

![Disease-causing and harmless positions](figures/disease_vs_harmless.png)

## Main findings
- Distance to DNA (angstroms): median 12.48 at disease-causing positions and 18.76 at harmless positions (p = 0.015)
- Surface exposure (0 = buried): median 0.09 at disease-causing positions and 0.36 at harmless positions (p = 2.3e-06)
- 94% of disease-causing and 27% of harmless mutations are in the DNA-binding domain
- 229 uncertain mutations share a position with a disease-causing one and are buried or near DNA

## Data
- ClinVar, downloaded 28 December 2026: 256 disease-causing, 165 harmless, 1062 uncertain
- Protein Data Bank structure 1TUP, chain B

## Method
Distance to DNA and relative surface exposure were measured with Biopython.
Each position was counted once and compared with a Mann-Whitney U test.

## Limits
- ClinVar experts may use the position of a mutation as evidence, so part of the difference is built in.
- The structure covers only part of the protein.
- The list of uncertain mutations is for research and is not a clinical classification.

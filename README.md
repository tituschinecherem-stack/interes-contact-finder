# interes-contact-finder

A lightweight Python tool using MDAnalysis to identify and export protein 
residues within a user-defined distance cutoff of a bound ligand, based on 
heavy-atom pairwise distance calculations.

---

## Overview

Inter-Res.py identifies all residues in a protein structure that fall within 
a specified distance of a bound ligand. It uses heavy-atom pairwise distance 
calculations and outputs results as a CSV file. It is useful for post-docking 
analysis, binding site characterization, and protein-ligand interaction studies.

---

## Requirements

- Python 3.7+
- MDAnalysis
- NumPy
- pandas

Install dependencies with:

    pip install MDAnalysis numpy pandas

---

## Usage

    python Inter-Res.py <pdb_file> <ligand_resname> <cutoff>

### Arguments

| Argument        | Description                                      | Example       |
|-----------------|--------------------------------------------------|---------------|
| pdb_file        | Path to the PDB structure file                   | protein.pdb   |
| ligand_resname  | Residue name of the ligand as found in PDB file  | LIG           |
| cutoff          | Distance threshold in Angstroms                  | 5.0           |

### Example

    python Inter-Res.py protein.pdb LIG 5.0

---

## Output

A CSV file named `interacting_residues.csv` is saved in the current working 
directory with the following columns:

| resname | resid |
|---------|-------|
| ALA     | 45    |
| GLU     | 78    |
| HIS     | 102   |

- resname — three-letter residue name
- resid   — residue sequence number from the PDB file

---

## Notes

- Only heavy atoms (non-hydrogen) are used for distance calculations.
- A cutoff of 4.0 – 6.0 Å is standard for detecting protein-ligand contacts.
- The ligand residue name is case-sensitive; check the HETATM records in your 
  PDB file to confirm the exact name.

---

## License

MIT License

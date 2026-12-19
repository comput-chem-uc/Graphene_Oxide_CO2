# "Molecular dynamics insights into CO<sub>2</sub> adsorption on graphene oxide flakes"

J. R. C. Santos, P. E. Abreu, and J. M. C. Marques



## DESCRIPTION OF FILES:


### GROMACS INPUT FILES:

We include the topology, the molecular dynamics parameters and the coordinates files to run MD Simulations for each system.

### DIRECTORY STRUCTURE

- `GRP/` – Pristine graphene.
- `GO_topol/` – Graphene oxide (GO).
- `GO-noEP/` – GO without epoxy groups.
- `GO-noOH/` – GO without hydroxyl groups.
- `GO-noOHnoEP/` – GO without hydroxyl and epoxy groups.
- `CO2_topol/` – CO₂ molecular model.
- `N2_topol/` – N₂ molecular model.
- `md_files/` – MD simulation parameter files.


Files in the "mdp_files" directory:

- "minim.mdp"     - example of input parameter file to run the energy minimization

- "nvt.mdp"       - example of input parameter file to run the temperature equilibration (NVT) at 300 K

- "md.mdp"        - example of input parameter file to run the main MD trajectory at 300 K



Files in the remaining directories:

"*.itp" – Molecular topology and force field parameter files.
"atomtypes.itp" – Atom type definitions and nonbonded parameters.
"*.atp" – Atom type and atomic mass definitions.
"*.gro" – Molecular coordinates in GROMACS format.
"*.xyz" – Molecular coordinates in XYZ format.
"*.data" – Molecular structure files in LAMMPS data format.
<br>



For help and support please contact: qtmarque@ci.uc.pt

GROMACS is freeware downloadable from https://www.gromacs.org/

(see GROMACS users manual for more info https://manual.gromacs.org/documentation/2019/index.html)

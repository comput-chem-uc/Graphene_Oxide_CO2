# "Highlighting the Adsorption of Triazine Herbicides onto Amino Acid-Functionalized Chitosan by Molecular Dynamics Simulations"

J. R. C. Santos, P. E. Abreu, and J. M. C. Marques



## DESCRIPTION OF FILES:


### GROMACS INPUT FILES:

We include the topology, the molecular dynamics parameters and the coordinates files to run MD Simulations for each system.


Files in the "triazines-chitosan_GROMACS-files" directory for each system:

"minim.mdp"     - input parameter file to run the energy minimization

"nvt.mdp"       - input parameter file to run the temperature equilibration (NVT)

"npt.mdp"       - input parameter file to run the pressure equilibration (NPT)

"md.mdp"        - input parameter file to run the main MD trajectory

"TRIAZINE_GMX.itp"   - topology file for each triazine molecule including the forcefield parameters

"triazine_atoms.itp" - atomtypes file of each triazine used in the simulation

"CTS*.itp"      - topology file for the chitosan models including the forcefield parameters

"cts*_atoms.itp"- atomtypes file used in the simulation for the chitosan models

"topol.top"     - topology file of the system

"solv.gro"       - system coordinates (chitosan model + neonicotinoid + solvent) file


<br>



For help and support please contact: qtmarque@ci.uc.pt

GROMACS is freeware downloadable from https://www.gromacs.org/

(see GROMACS users manual for more info https://manual.gromacs.org/documentation/2019/index.html)

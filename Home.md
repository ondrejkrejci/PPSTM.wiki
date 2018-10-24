# Probe Particle Scanning Tunnelling Microscopy (PPSTM) simulation package:

Written in Python 2.7 (operating language)/C++ (heavy machinery, via C_types) or optionally Python/OpenCL for run on graphics card. The later option works only for one example and is under (sleeping) development.

3 compilations working and tested:
Linux-serial -- (default)
OpenMP parallelization -- Just change your Makefile to Makefile-OMP .
MAC-serial -- Just change your Makefile to Makefile-mac .

Makefiles are in **cpp/** folder.

Mainly developed at: Institute of Physics of the Czech Academy of Sciences, Czech Republic [[https://www.fzu.cz/en]] ; with help from: EMPA, Switzerland [[https://www.empa.ch/web/empa/]] and Aalto University, Finland [[https://www.aalto.fi/]] .

The structure of the code and how its work is explained mainly in the literature: 
- __Main principle of **STM** and **dI/dV** calculations:__ Ondrej Krejčí, Prokop Hapala, Martin Ondráček, and Pavel Jelínek, Principles and simulations of high-resolution STM imaging with a flexible tip apex, Phys. Rev. B 95, 045407 – Published 6 January 2017 [[https://journals.aps.org/prb/abstract/10.1103/PhysRevB.95.045407]]
- __Main principle of **IETS** calculations and usage of //d//-sample orbitals:__ Bruno de la Torre, Martin Švec, Giuseppe Foti, Ondřej Krejčí, Prokop Hapala, Aran Garcia-Lekue, Thomas Frederiksen, Radek Zbořil, Andres Arnau, Héctor Vázquez, and Pavel Jelínek, Submolecular Resolution by Variation of the Inelastic Electron Tunneling Spectroscopy Amplitude and its Relation to the AFM/STM Signal, Phys. Rev. Lett. 119, 166001 – Published 16 October 2017 [[https://journals.aps.org/prl/abstract/10.1103/PhysRevLett.119.166001]]

- __More detailed description in a thesis of Ondřej Krejčí: DFT simulations of interaction of organic molecules with oriented surfaces , chapters 4 and 8. They also contain the original papers:__ [[https://dspace.cuni.cz/bitstream/handle/20.500.11956/94029/IPTX_2013_1_11320_0_423251_0_142561.pdf?sequence=1&isAllowed=y]]

- __WIKI pages of the NANOSURF group (IOP ASCR) containing examples, tests and description of the files and some proceuders:__ [[https://nanosurf.fzu.cz/wiki/doku.php?id=probe_particle_stm]]

- __For simulations of images obtained with flexible tip apexes please read about the Probe Particle Model (PP-AFM), whose calculations are necessary for these types of simulations:__ [[https://github.com/ProkopHapala/ProbeParticleModel/wiki]] and [[https://nanosurf.fzu.cz/wiki/doku.php?id=probe_particle_model]]

For the runs with flexible tip apexes and for storing in _xsf_ and _npy_ format it is important to have linked PP-AFM code as **PPAFM** symbolic link in your **PPSTM** directory and **pyProbeParticle** , too. You can easily do it by running: _install_PPAFM.sh_ .

### PPSTM_simple.py

- Fully automatic (closed) python script for STM and/or dIdV calculations with **stiff** single atom or **flexible** tip-apex for calculations of systems on metallic/semiconductor substrates for sample biases between (-2,+2) volts:

You can copy this script to directory with your (DFT and/or PP-AFM) pre-calculations, set properly _ppstm_path_ to your PPSTM code (DO NOT USE > $HOME < for the path, both absolute or relative is working) and you can run the script in the folder. Later you will have a possibility to see what options you used for the calculations.

The first part of the script contains variables that you can change, so the code would do, what you want. There is an brief explanation for each variable  at the end of the line in comments. The script should be self-explaining.

The script can handle DFT inputs pre-calculated from _Fireball_, _CP2K_, _FHI-AIMS_ and _GPAW_ (in LCAO mode) codes. How to prepare those inputs is explained here: [[https://nanosurf.fzu.cz/wiki/doku.php?id=creating_inputs]] . The script was tested for first three DFT-codes (fell free to test GPAW, but it has known problems for handling **d** orbitals on the sample and if any Hydrogens are not at the end of contributing atoms).

For __CP2K__ and __FHI-AIMS__ spin-polarized calculations can be handled as well. You can choose > alpha < = > up < spin, > beta < = > down <  spin or > both < spins contributing to your current.

Various Periodic Boundary Conditions (PBC) can be used, but beware:

_i)_ the script cannot use multiple **k-points** (it can read only **Gamma** **k**-point data), therefore that used supercell has to be big enough so the **Gamma** point will describe the electronic state of your sample properly.

_ii)_ The script do not fold the scanning points into the original cell, therefore you can (sometimes) find the > ends < of your geometry with > boundary effects < taking place there. If electronic structure is right_ (!), those effect cannot penetrate inside into the inner part of the original super cell, but they affect couple of Å nearby the end of geometry.  

_iii)_ If electronic structure is OK you can: a) enlarge the amount of multiplied cells and use the inner part or TO BE CONTINUED ...
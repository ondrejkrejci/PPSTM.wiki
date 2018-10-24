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
Dataset Description – ITSC Fault Data from PMSG (FEM-Based)

This dataset contains Finite Element Method (FEM)–generated electrical
current data for a Permanent Magnet Synchronous Generator (PMSG)
operating under Inter-Turn Short Circuit (ITSC) faults.

Contents

-   currents.mat
    Contains the three-phase stator current waveforms of the PMSG under
    ITSC fault conditions.

-   NSC phase a.mat

-   NSC phase b.mat

-   NSC phase c.mat
    These files contain the phase of the Negative Sequence Components (NSC) under ITSC fault in phase
    a, b, and c, with 150 HZ respectively.

-   NSC.mat
    Contains the overall of the phase of negative sequence signal extracted from the
    three-phase currents (severity varies from 5% up to 83%. in 50,100 and 150HZ).

Fault and Simulation Details

-   The data is generated from FEM simulations of a PMSG subjected to
    ITSC faults.
-   Fault severity varies from 5% up to 83%.
-   Simulations are performed for multiple supply frequencies:
    50 Hz, 100 Hz, and 150 Hz.
-   Each dataset represents a different fault severity and frequency
    condition.



Format

All files are provided in MATLAB .mat format, ready for loading using:

    load('filename.mat');

Citation

If you use this dataset, please cite the corresponding 
publication once available.

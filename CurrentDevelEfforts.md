# Current development efforts

This page contains a summary of the current development efforts, name of people in charge, and the current status. If you want to contribute on the same feature, please contact the person in charge to coordinate and avoid to duplicate the work. If you want to start working on a new feature, it would be very useful if you drop a message to the wannier developers so we can add your contribution to the list.

## Current efforts
### Yambo interface
* *Person in charge*: A. Marrazzo (EPFL, CH)
* *Description*: Write an interface between Yambo and Wannier90, taking into account the possibility that eigenvalues need to be resorted if GW corrections swap them.
* *Status*: almost completed

### Add spinors to the VASP interface
* *Person in charge*: D. Fritsch (ETHZ, CH)
* *Description*: Coordinate the work to add the spinors to the VASP interface
* *Status*: To start

### non-collinear with ultrasoft in pw2wannier90
* *Person in charge*: F. Thoele (ETHZ, CH), T. Koretsune (Riken, JP)
* *Description*: Add non-collinear support with ultrasoft pseudos to the QE interface (pw2wannier90)
* *Status*: Just needs to be committed into the QE SVN

### AiiDA plugin for Wannier90
* *Person in charge*: G. Prandini (EPFL, CH)
* *Description*: Development of a plugin for AiiDA to be able to automate Wannier90 runs
* *Status*: Almost finished

### SIESTA interface
* *Person in charge*: J. Junquera (Unican, ES)
* *Description*: Wannier90 Interface for the SIESTA code
* *Status*: Works in the post-processing mode, needs testing in library mode

### CP2K interface
* *Person in charge*: J. Hutter (U. Zurich, CH)
* *Description*: Wannier90 Interface for the CP2K code
* *Status*: In development

### Matrix elements of the position operator
* *Person in charge*: P. Garcia Fernandez (Unican, ES)
* *Description*: Output the matrix elements of the position operator between Wannier functions in a format similar to the one for the Hamiltonian (seedname_hr.dat file)
* *Status*: to be merged

### Gollum interface
* *Person in charge*: V. Suarez (U. Oviedo, ES)
* *Description*: Wannier90 Interface for the Gollum code
* *Status*: In development


## Recently completed efforts

### Symmetry-adapted Wannier functions
* *Person in charge*: Y. Nomura (Riken, JP), T. Koretsune (Riken, JP)
* *Description*: Implement the code to compute the symmetry-adapted Wannier functions
* *Status*: Merged (the required changes to the pw2wannier90.x Quantum ESPRESSO interface should be merged soon into the QE repository)

### Improvements to the interpolation routines
* *Person in charge*: L. Paulatto (UPMC Paris, FR)
* *Description*: Improve the interpolation routines (bands and operator interpolation) to shift WFs into the Wigner-Seitz cell centred on the other WF when computing matrix elements
* *Status*: Merged; it is an input flag `use_ws_distance` (currently set to false by default, i.e. the old behaviour)

### Test suite for Wannier90 and integration with Travis-CI
* *Person in charge*: S. Poncé (Oxford University, UK)
* *Description*: Implement the infrastructure for having tests in Wannier90, integrate it both with the test farms used for the EPW code (nightly builds) and with Travis-CI
* *Status*: Test-suite merged, Travis-CI integration activated
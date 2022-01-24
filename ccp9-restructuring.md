## CCP9 restructuring of Wannier90 source
24 Jan 2022

### Overview

The Wannier function representation provided by Wannier90 is extremely useful for the calculation of diverse materials properties and forms an important part in many research workflows.  Wannier90 both uses the outputs of various ab initio codes and provides the inputs for various advanced studies which require an efficient real-space representation of the band structure problem.  As part of the UK's CCP9 project, restructuring of the Wannier90 source has been conducted with the aim of constructing a library interface to Wannier90 functionality capable of being invoked in a parallel (MPI) environment and to perform at scale.  This objective places some new requirements on the Wannier90 code and motivated the following significant code changes:

- the elimination of "common blocks" (shared module data), which previously caused the operation of Wannier90 to be highly "state-full."  Where in the past data members and control parameters were setup in the share module data before subsequent function calls would act on the stored data, it is desirable for library subroutines to operate exclusively upon data passed as formal arguments;

- the large number of variables controlling the action of different functions and representing different physical quantities have been grouped together as new defined types allowing formal argument lists to be shorter and less susceptible to error.  As well as making the meaning of different variables more obvious, type checking provides significant protection against errors in argument lists;

- in particular, variables and properties of fundamental nature, where no ambiguity is possible, have not been encapsulated in new data types;

- input parameters, type definitions and i/o routines required for wannier90.x and postw90.x have been separated from each other.  They are now organised in different files and to allow the (almost) completely independent operation of the two executables or corresponding library routines;

| file                              | purpose                                                |
|-----------------------------------|--------------------------------------------------------|
| src/wannier90_readwrite.F90       | io routines specific to wannier90.x                    |
| src/wannier90_types.F90           | types specific to operation of wannier90.x             |
|                                   |                                                        |
| src/readwrite.F90                 | io routines used by both wannier90.x and postw90.x     |
| src/types.F90                     | types used by both wannier90.x and postw90.x           |
|                                   |                                                        |
| src/postw90/postw90_readwrite.F90 | io routines specific to postw90.x                      |
| src/postw90/postw90_types.F90     | types specific to operation of postw90.x               |


- MPI communicators, originating in the calling program, are passed as explicit arguments to all parallel routines;

- print output from the code is directed to a stream that is to be provided by the calling program (no assumption is made about this); and

- redesigning the handling of error conditions to ardently defer program exit to the calling program.  Error conditions potentially generated at different parts of the code are caught after each subroutine call, returned up the call graph, and passed to the calling function as an error code together with informative message.

Complete argument lists allow calling of library functions from other programming languages (with a view to a python interface to wannier90) and thorough definition of "intent" on subroutine arguments protects against programming errors.  The top level executables wannier90.x and postw90.x now consist essentially of wrappers around core library routines, calling mpi_init() and mpi_finalise().

Convenience functions are being developed that expose the core Wannier90 functionality--the set of subroutines and their arguments--with more or less complexity and that provide alternative ways (alongside reading of the control file) to set or reset variables and control Wannier90 behaviour.

### Programmer's guide

New additions or modifications to the code should take into account the following changes.

1. Error handling is now more involved.  Because fortran has no mechanism to throw/catch errors, this behaviour is emulated by setting a variable to denote the error condition and immediately returning from the current subroutine.  Here is shown how to set the error for the case of an allocate call that did not return successfully, the variable storing the error state is called `error`:

   ```Fortran
    allocate (cwb(num_wann, num_bands), stat=ierr)
    if (ierr /= 0) then
      call set_error_alloc(error, 'Error allocating cwb in dis_extract')
      return
    endif
   ```

   The error condition can be set by various routines, they differ only in that they store a different (integer) code for return to the calling program.  Other examples are: `set_error_input(error, 'some message')'`, or `set_error_fatal(error, 'some message')'`.  The different error kinds are defined in src/error.F90.

   Any call to a subroutine or function that is capable of causing an error condition (and therefore expects an error variable as an argument) must test immediately whether or not the error condition has been set and, if so, also return immediately.  We have implemented the error variable as allocatable: the test for an error is whether or not the variable (here called `error`) is allocated.

   ```Fortran
    if (lsitesymmetry) then
      call sitesym_symmetrize_u_matrix(sitesym, u_matrix, num_bands, num_wann, num_kpts, num_wann, &
                                       stdout, error)
      if (allocated(error)) return
    endif
   ```

   If the error variable is always declared as `intent(out)`, then the runtime system will identify (fatally) any call to the function when an already allocated error variable is passed.  This will allow the identification of any (preceding) error that was not correctly handled in this way (i.e. failure to check the error variable on subroutine return).

2. Data should not be added to the various modules, instead new variables should be added to the existing defined types, if appropriate, or a new type should be created and instances of this passed down the call tree as subroutine arguments.  New types should be added to src/postw90/postw90_types.F90, src/wannier90_types.F90 or src/types.F90 as is most fitting (see table above).

3. The `error` variable and the communicator `comm` should ideally be kept as the final two arguments to subroutines (unless optional arguments are truly necessary).

4. Don't anywhere assume MPI_COMM_WORLD: use the `comm%comm` variable.

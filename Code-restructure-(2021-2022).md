## CCP9 restructuring of Wannier90 source
24 Jan 2022

### Overview

The Wannier function representation provided by Wannier90 is extremely useful for the calculation of diverse materials properties and forms an important part in many research workflows.  Wannier90 both uses the outputs of various ab initio codes and provides the inputs for various advanced studies which require an efficient real-space representation of the band structure problem.  As part of the UK's Computational Collaborative Project for the Study of the Electronic Structure of Condensed Matter (CCP9), we have been working on restructuring the Wannier90 source with the aim of creating a library interface to Wannier90 functionality that is capable of being invoked by an external calling program in a parallel (MPI) environment and that is able to perform at scale.  This objective places some new requirements on the Wannier90 code and has motivated some significant changes to the structure of the code since the last release (v3.1.0).

**Stage 1**: [complete] 
- Pull request [PR #360](https://github.com/wannier-developers/wannier90/pull/360): explicit passing of arguments to subroutines rather than "use"-ing module variables. 

**Stage 2**: [complete]
- Pull request [PR #394](https://github.com/wannier-developers/wannier90/pull/394)

- Further work to eliminate "common blocks" (shared module data), which previously caused the operation of Wannier90 to be highly "state-full".  Instead of data members and control parameters being set up in shared module data, with subsequent function calls acting on the stored data, library subroutines operate exclusively upon data passed as formal arguments;

- The large number of variables controlling the action of different functions and representing different physical quantities have been grouped together as new defined types allowing formal argument lists to be shorter and less susceptible to error.  As well as making the meaning of different variables more obvious, type checking provides significant protection against errors in argument lists;

- Only a small number of variables and properties of a fundamental nature, where no ambiguity is possible, have not been encapsulated in new data types;

- Input parameters, type definitions and i/o routines required for wannier90.x and postw90.x have been separated from each other.  They are now organised in different files and to allow the (almost) completely independent operation of the two executables or corresponding library routines;

| File                              | Purpose                                                |
|-----------------------------------|--------------------------------------------------------|
| src/wannier90_readwrite.F90       | io routines specific to wannier90.x                    |
| src/wannier90_types.F90           | types specific to operation of wannier90.x             |
|                                   |                                                        |
| src/readwrite.F90                 | io routines used by both wannier90.x and postw90.x     |
| src/types.F90                     | types used by both wannier90.x and postw90.x           |
|                                   |                                                        |
| src/postw90/postw90_readwrite.F90 | io routines specific to postw90.x                      |
| src/postw90/postw90_types.F90     | types specific to operation of postw90.x               |


- MPI communicators, originating in the external calling program, are passed as explicit arguments to all parallel routines (therefore don't assume MPI_COMM_WORLD but use the `comm%comm` variable); and

- Print output from the code is directed to a stream that is to be provided by the calling program (no assumption is made about this).

Data should not be added to the various modules, instead new variables should be added to the existing defined types, if appropriate, or a new type should be created and instances of this passed down the call tree as subroutine arguments.  New types should be added to src/postw90/postw90_types.F90, src/wannier90_types.F90 or src/types.F90 as is most fitting (see table above).

The top level executables wannier90.x and postw90.x now consist essentially of wrappers around core library routines, calling mpi_init() and mpi_finalize().

**Stage 3** [in progress, timeframe: April 2022]
- Pull request [PR #412](https://github.com/wannier-developers/wannier90/pull/412)

- redesign of the handling of error conditions to ardently defer program exit to the calling program.  Error conditions potentially generated in different parts of the code are caught after each subroutine call, returned up the call graph, and passed to the calling function as an error code together with informative message. This approach has been in part inspired by the work of Bálint Aradi on [ErrorFx](https://github.com/aradi/errorfx).

**Stage 4** [in preparation]
- Convenience functions are being developed that expose the core Wannier90 functionality--the set of subroutines and their arguments--with more or less complexity and that provide alternative ways (alongside reading of the control file) to set or reset variables and control Wannier90 behaviour.

### Notes for programmers about error handling

Following Stage 3, error handling is now more involved.  Because fortran has no mechanism to throw/catch errors, this behaviour is emulated by setting a variable to denote the error condition and immediately returning from the current subroutine.  Here is shown how to set the error for the case of an allocate call that did not return successfully, the variable storing the error state is of type `type(w90_error_type)`, here is an instance called `error`:

   ```Fortran
    allocate (cwb(num_wann, num_bands), stat=ierr)
    if (ierr /= 0) then
      call set_error_alloc(error, 'Error allocating cwb in dis_extract',comm)
      return
    endif
   ```

`type(w90_error_type)` is defined in the `w90_error` module (source file `src/error.F90`).  The MPI communicator `comm` argument to the error setting functions (see below) is required because the error system is designed to be aware of error conditions triggered by other MPI ranks.

Instances of `type(w90_error_type)` are used with the `allocatable` attribute and are allocated when an error is encountered.

Immediately after any call to a subroutine or function that is capable of causing an error condition (where an error variable is passed as an argument), the status of the error variable must be tested.  The test for an error is whether or not the variable (here called `error`) is allocated.

   ```Fortran
    if (lsitesymmetry) then
      call sitesym_symmetrize_u_matrix(sitesym, u_matrix, num_bands, num_wann, num_kpts, num_wann, &
                                       stdout, error, comm)
      if (allocated(error)) return
    endif
   ```

If the error variable is not checked and is passed to a subsequent subroutine already allocated, this will cause the code to exit with an `untrapped error` message, intended to identify programming mistakes (failure to check error status). This works because the error variable is always declared as `intent(out)`, then the runtime system will deallocate the error variable in any subroutine call where it is already allocated.  The deallocation invokes an additional subroutine via fortran's `final` mechanism.

Summary:
1. Always pass the error variable of type `type(w90_error_type)`, from the `w90_error` module, to any subroutines that may encounter error;
2. The error variable must have the ``intent(out)`` property;
3. Include a meaningful message when setting an error condition using a `set_error_` subroutine (see table below);
4. Immediately `return` after setting an error condition;
5. Immediately after every subroutine call, test whether the error variable has been allocated and, if it has, then `return` immediately; and
6. The `error` variable and the communicator `comm` should ideally be kept as the final two arguments to subroutines (unless optional arguments are truly necessary).

The error condition can be set by various routines, they differ only in that they store a different (integer) code for return to the calling program.  The different error kinds are defined in src/error.F90.

| Subroutine                         | Intended use                                           |
|------------------------------------|--------------------------------------------------------|
| set_error_fatal(err, mesg, comm)   | generic fatal error                                    |
| set_error_alloc(err, mesg, comm)   | error allocating                                       |
| set_error_dealloc(err, mesg, comm) | error deallocating                                     |
| set_error_mpi(err, mesg, comm)     | error encountered in an mpi call                       | 
| set_error_input(err, mesg, comm)   | erroneous input                                        |
| set_error_file(err, mesg, comm)    | error on file open                                     |
| set_error_unconv(err, mesg, comm)  | non-fatal indication that convergence is not achieved  |
| set_error_warn(err, mesg, comm)    | generic non-fatal error (warning)                      |

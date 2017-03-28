We have identified four main "tasks" to investigate/work on, that might potentially be started in parallel.

* **Convert the code to be "thread-safe" (i.e., no 'saved'/global variables, but pass them all in a
  global datastructure)**
  * no saved data in the modules: it means we need data in derived types (and perhaps the main holding object is a derived type of derived types). This enables the code to handle multiple instances.
  * Re-entrant -> no saved data. everyone dellocated by the end of the run. Or a function to deallocate?
  * Possible idea (at least as a first step): mirror the current structure of the code; every module with public variables is converted to a derived type whose members are the current public variables. They are all grouped in a global 'w90' derived datatype, that is the one passed around
* **Properly take care of the error messages, don't stop but return a error message back to the caller**
  * Remove all `stop` calls in functions
  * Note: it's not sufficient to rewrite io_error: if this is called, some internal variables might be set to keep track of the error, but we need to have some kind of 'exception' management that is propagated up to the caller, when io_error is called deep inside a routine
  * all library functions must give return code to say what error happened (when different from zero). Do we need to pass other info (human-readable information? Or integers/floats to allow the outer codes to do some automatic recovery?)
* **Write down a specification document with what we think should be called from a library, and what probably could stay just in the executable**
  * e.g.: does it make sense to make library calls for BoltzWann? Or this can stay in the main executable?
  * To be later discussed with the community
  * Explicitly list the outputs of each 'core' library function (and the dependencies)
  * Rough initial discussion:
    * Initialisation
    * Disentangle 
    * Wannierise
    * Interpolation (just core routines to get back arrays; the outer caller will decide to pass e.g. the correct k-points for a band structure, get back an array of energies and then take care externally for plotting etc.). Basically a library interface to geninterp. We need also to allow external codes to interpolate other operators beside H (derivatives, and others?)
    * WF on a real-space grid (again probably only get back arrays)
  * Postw90 routines: needs discussion on which need to be in the library; they would all depend on Wannierise (e.g. Berry, Boltzwann, ...)
* **Start prototyping an external caller that would use the library (in Fortran, or probably start directly from Python also to make sure we never use concepts that are too specific to Fortran.**
  * Idea behind it: eventually, the main wannier90 should use the library
  * There is still the possibility that some logic is only in wannier_prog, but the core logic should be in the library
  * Understand how to avoid creation of files: probably the library should only set internal arrays, and the caller can get those back. Main wannier_prog will have the plotting/file writing routines (e.g. XSF, ...). We could still have these callable from the library (optionally), we have though probably to pass a filename from the outside (e.g. if there are multiple instances of W90 running concurrently, called from the same main code, in different MPI communicators)
  * output files, one option: pass open unit for standard output; think to a library call to open a file and return a handle (and one to close the file) so the library can be called also from non-fortran codes.
    * Is this a good idea? Maybe for the global output.
    * Otherwise, pass a filename, and Fortran takes care of producing an output?
  * How to get the data into the code? Higher level program shouldn't need to know about derived types. We should use a flat interface, where we ask Wannier in a library call to allocate a new derived type are return to the outer code an integer handle, that is then passes in each library call to set the internal values.
  * Function call to preform actions (wannierise) and to return values, e.g. `w90_get_u` `w90_get_spreads` `w90_get_centres`.  
    * Maybe we want to have a single function to get back properties, that receives a string telling what to return? Something like, from python "pseudocode"):
      ```
      the_size = W90SizeObject()
      w90_get_size('energy', the_size)
      numpy_array_var = w90_allocate(the_size)
      w90_get('energy', numpy_array_var)
      ```
    * Note: we might want to access interpolated properties too. Aim: write the core routines (e.g. only to get arrays) and developers will add the functions they are interested in, or eventually plot them using either our routines, or their own routines.


* More general discussions (mainly on input/wannier -pp/nnkp file, Amn vs. projections, or k-points):
  * projections currently in win file. Instead, core library should work with `Amn`. Be careful about guiding centres!!
  * Also, maybe the part generating the nnkp can be a different module, and the main module instead takes care of minimisation of the spread. 
  * Amn will need to be optional when automatic minimisation is implemented.
  * k-points: add a function to which you can pass `mp_grid` and returns list of k-points. These two pieces of information can then be passed to the main library routine. Probably it's ok to keep the redundancy (both `mp_grid` and the explicit list) because in the future it might be possible to pass only the irreducible BZ?
  * how to deal with b-vectors: input to wannier library mode, but we also provide a utility function to avoid people reimplement it? (Probably, same thing as for the k-points)

* Parallelisation
  *  long term project, but need to scope out before library finalised (but currently - March 2017 - we might have it already in place)
  * parallelisation strategies (these are the two extremes, we can tune the # of CPUs for each of the two tasks):
    * Gamma only (parallelise diagonalization of large matrices)
    * lots of k-points (parallelise on k-points)
  * Question: we need to choose how do we set the # of CPUs for the two levels, and if we freeze only these two levels, or we want to be able to pass parallelisation options more generally so we can extend this in the future
  * From a library point of view, we need to understand how to pass this info. Probably in a very initial setup function call. Check also from python from the multiprocessing module.
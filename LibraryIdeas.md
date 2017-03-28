* Main wannier90 should use the library

* Avoid creation of files - so all in function calls

* projections currently in win file. Instead, core library should work with `Amn`. Be careful about guiding centres!!
* Also, maybe the part generating the nnkp can be a different module, and the main module instead takes care of minimisation of the spread. 
* Amn will need to be optional when automatic minimisation is implemented.
* k-points: add a function to which you can pass `mp_grid` and returns list of k-points. These two pieces of information can then be passed to the main library routine. Probably it's ok to keep the redundancy (both `mp_grid` and the explicit list) because in the future it might be possible to pass only the irreducible BZ?

* Remove all `stop` calls in functions

* Output:
  * all library functions must give return code to say what error happened (when different from zero)
  * output files: pass open unit for standard output; think to a library call to open a file and return a handle (and one to close the file) so the library can be called also from non-fortran codes

* parallelisation
  *  long term project, but need to scope out before library finalised
  * parallelisation strategies (these are the two extremes, we can tune the # of CPUs for each of the two tasks):
    * Gamma only (parallelise diagonalization of large matrices)
    * lots of k-points (parallelise on k-points)
  * Question: we need to choose how do we set the # of CPUs for the two levels, and if we freeze only these two levels, or we want to be able to pass parallelisation options more generally so we can extend this in the future
   
* no saved data in the modules: it means we need data in derived types (and perhaps the main holding object is a derived type of derived types). This enables the code to handle multiple instances.
* Re-entrant -> no saved data. everyone dellocated by the end of the run.
* How to get the data into the code? Higher level program shouldn't need to know about derived types. We should use a flat interface, where we ask Wannier in a library call to allocate a new derived type are return to the outer code an integer handle, that is then passes in each library call to set the internal values.
* Function call to preform actions (wannierise) and to return values, e.g. `w90_get_u` `w90_get_spreads` `w90_get_centres`. 
  * Note: we might want to access interplated properties too. Aim: write the core routines and developers will add the functions they are interested in.

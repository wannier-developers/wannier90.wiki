Main wannier90 should use the library

Avoid creation of files - so all in function calls.

projections currently in win file.
   - core library should work with Amn      guiding centres!!

k-points:   pass mp grid - returns list of k-points
   issue with irreducible BZ?

Output:
   all functions give return code or flag  - error cases!!
   output files - pass open unit for standard output

No stop calls in functions

parallelisation
   long term project - but need to scope out before library finalised
   strategies:    Gamma only
                  lots of k-points
  how do we set this?
   
Documentation
https://pypi.python.org/pypi/FORD

Coding style
https://wiki.abinit.org/doku.php?id=developers:coding_rules
https://www.cp2k.org/dev:codingconventions

Actions

no saved data in the modules - means we need data in derived types (and perhaps the main holding object is a derived type of derived types). This enables the code to handle multiple instances.
Re-entrant -> no saved data. everyone dellocated by the end of the run.

How to get the data into the code? Higher level program shouldn't need to know about derived types.

Function call to preform actions (wannierise) and to return values eg w90_get_u w90_get_spreads w90_get_centres. Might want to access interplated properties too. Aim it to write the core routines and developers will add the functions they are interested in.

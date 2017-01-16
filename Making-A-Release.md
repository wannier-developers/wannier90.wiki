To make a release:

Preliminary steps
* Update various files, including:
  * Release number (in the code, in the docs and tutorial, ...)
  * Readme
  * Changelog
  * Contributors (also in the code header and the Readme)
  * Update year in header of each file if needed
  * The Makefile to produce a tar.gz with the correct name
* Check on the test farm if all compilers work 
* Recompile docs and add/commit the final pdf into ``doc/compiled_doc`` replacing old versions (do it only when you are sure the PDF is final, to avoid the increase of the repository size with too many PDFs).
* The FORD docs?
* [to be completed...]

Finally:
* Create a tag with format ``vX.Y`` or   ``vX.Y.Z``: first go in the ``develop`` branch 
  (updated, i.e. at the latest commit) and run (in the main repo, not in your fork):
  
  ``git tag vX.Y.Z``

 This will tag the latest commit. Run ``git tag -l`` to check that the new tag follows the same syntax of the other ones, and that there are no spurious tags.

* Push the tags to the official repository:

  ``git push --tags``

* Merge ``develop`` into ``master`` (with a pull request from the website)
  
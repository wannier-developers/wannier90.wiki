## How to merge the most recent work on the official repository into my fork

After cloning your fork, you need to do only once the following operation to reference the official repository as "upstream":

`git remote add upstream https://github.com/wannier-developers/wannier90.git`

Then, every time you want to merge:

* first commit all your changes (and if you want, also push them to your repository)
* then, run `git fetch upstream` to copy in a local git cache all the changes that have happened in the official "upstream" repository
* finally, run `git merge upstream/develop` to merge all "official" changes in your branch

At this stage, three different things can happen:

* a
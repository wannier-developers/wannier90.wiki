# FAQ
## General Questions
### What is wannier90?
wannier90 is a computer package, written in Fortran90, for obtaining maximally-localised Wannier
functions, using them to calculate bandstructures, Fermi surfaces, dielectric properties, sparse Hamiltonians and many things besides.

### Where can I get wannier90?
The most recent **release** of wannier90 may be found on the website [http://www.wannier.org.](http://www.wannier.org) However, the most recent stable version may be obtained by cloning the develop branch of the [wannier-developers/wannier90](https://github.com/wannier-developers/wannier90) GitHub repository.

### Is wannier90 free?
Yes! wannier90 is available for use free-of-charge under the GNU General Public Licence. See the file
LICENSE that comes with the wannier90 distribution or the GNU homepage at [http://www.gnu.org.](http://www.gnu.org)

## Getting Help
### Is there a Tutorial available for wannier90?
Yes! The **examples** directory of the wannier90 distribution contains input files for a number of tutorial
calculations. The **doc** directory contains the accompanying tutorial handout.

### Is there a Solution booklet for the Tutorial?
Yes! Starting from release 3.0 you can found a solution booklet in the **doc** directory.

### Where do I get support for wannier90?
There are a number of options:
1. The wannier90 User Guide, available in the **doc** directory of the distribution, and from the
webpage ([link](http://www.wannier.org/user_guide.html))
2. The wannier90 webpage for the most recent announcements ([http://www.wannier.org](http://www.wannier.org))
3. The wannier90 mailing list (see [http://www.wannier.org/forum.html](http://www.wannier.org/forum.html))
4. For technical issues about the wannier90 code, the GitHub repository (see [https://github.com/wannier-developers/wannier90](https://github.com/wannier-developers/wannier90)), where you may raise issues or ask questions about the **code**.

### Is there a mailing list for wannier90?
Yes! You need to register: go to [http://www.wannier.org/forum.html](http://www.wannier.org/forum.html) and follow the instructions.

## Contributing
### I think I found a bug. How do I report it?
* Check and double-check. Make sure it’s a bug.
* Check that it is a bug in wannier90 and not a bug in the software interfaced to wannier90.
* Check that you’re using the latest version of wannier90.
* Check if an issue or a pull-request has already been raised to solve the same bug.
* Raise an issue on the GitHub repository (https://github.com/wannier-developers/wannier90/issues)
* If you know how to fix the bug then make a pull-request. Your fix must comply to the wannier90 contributor guides in order to be accepted (see [https://github.com/wannier-developers/wannier90/wiki/ContributorsGuide](https://github.com/wannier-developers/wannier90/wiki/ContributorsGuide))

### I have got an idea! How do I report a wish?
We’re always happy to listen to suggestions. The best way to report a suggestion/wish is by raising an issue on the issues page ([https://github.com/wannier-developers/wannier90/issues](https://github.com/wannier-developers/wannier90/issues)) of the wannier90 GitHub repository. In this way, the wannier90 developers have a record of your suggestion and can attach a label to it. This will also increase the chances that your idea will be implemented by other contributors. Alternatively, you may send an email to the wannier90 developers.

### I want to help! How can I contribute to wannier90?
Great! There’s always plenty of functionality to add. The best way to contribute is to make a pull-request to the develop branch of the wannier90 GitHub repository ([https://github.com/wannier-developers/wannier90](https://github.com/wannier-developers/wannier90)). Your contribution must comply to the wannier90 Contributors guidelines (see [https://github.com/wannier-developers/wannier90/wiki/ContributorsGuide](https://github.com/wannier-developers/wannier90/wiki/ContributorsGuide))

###  I like wannier90! Should I donate anything to its authors?
Our Swiss bank account number is... just kidding! There is no need to donate anything, please just
cite our latest paper (see the > **How to cite** > section on the home page of the wannier90 GitHub repository) in any publications that arise from your use of wannier90.

## Installation
### How do I install wannier90?
Follow the instructions in the file [README.install](../../wannier90/blob/develop/README.install) in the main directory of the wannier90 distribution.

### Are there wannier90 binaries available?
Not at present.

### Is there anything else I need?
Yes. wannier90 works on top of an electronic structure calculation.
At the time of writing there are public, fully functioning, interfaces between wannier90 and Quantum ESPRESSO ([https://www.quantum-espresso.org/](https://www.quantum-espresso.org/)),
abinit ([http://www.abinit.org](http://www.abinit.org)), siesta ([https://launchpad.net/siesta](https://launchpad.net/siesta)), VASP ([https://www.vasp.at](https://www.vasp.at)), Wien2k ([http://www.wien2k.at](http://www.wien2k.at)), fleur ([http://www.flapw.de](http://www.flapw.de)), OpenMX ([http://www.openmx-square.org/](http://www.openmx-square.org/)), GPAW ([https://wiki.fysik.dtu.dk/gpaw/](https://wiki.fysik.dtu.dk/gpaw/)).
To use wannier90 in combination with Quantum ESPRESSO (a plane-wave, pseudopotential, density-functional
theory code) you will need to download it either from 
the webpage [http://www.quantum-espresso.org](http://www.quantum-espresso.org) or from the GitLab repository of the Quantum ESPRESSO Foundation [https://gitlab.com/QEF/q-e](https://gitlab.com/QEF/q-e). Then compile the pw program and the wannier90 interface
program pw2wannier90. For instructions, please refer to the documentation that comes with the
quantum ESPRESSO distribution.
For examples of how to use pw and wannier90 in conjunction with each other, see the wannier90
Tutorial.
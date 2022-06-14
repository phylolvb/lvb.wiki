This wiki guide relates to LVB 4.0 (June 2022)

# LVB

***Phylogenetic Software Package***

LVB is a maximum-parsimony (MP) phylogenetic inference tool currently under development by the [*Barker Lab Group*](https://www.ed.ac.uk/profile/daniel-barker) at the University of Edinburgh. LVB utilises a simulated annealing algorithm to aid searches within tree space.

Current Developers:\
[*Joseph Guscott*](https://github.com/josephguscott)\
[*Daniel Barker*](https://www.ed.ac.uk/profile/daniel-barker)

[![](https://img.shields.io/badge/Build-Passing-brightgreen)](https://github.com/phylolvb/lvb/releases/tag/3.5)
[![](https://img.shields.io/badge/Core%20Tests-Passing-brightgreen)]()
[![](https://img.shields.io/badge/Current%20Release-3.5-blue)](https://github.com/phylolvb/lvb/releases/tag/3.5)
[![](https://img.shields.io/badge/Release%20Date-02%2F2019-blue)](https://github.com/phylolvb/lvb/releases/tag/3.5)\
[![](https://img.shields.io/badge/DOI%3A-https%3A%2F%2Fdoi.org%2F10.1093%2Fbioinformatics%2Fbtg402-blue)](https://doi.org/10.1093/bioinformatics/btg402)

# Getting Started

***Download and Compile***

To checkout the current source code and compile:

~~~~
git clone https://github.com/phylolvb/lvb
cd lvb/
~~~~

Serial array version:
~~~~
make
~~~~

Hash version:
~~~~
make -f Makefile.HASH
~~~~

MapReduce version:
~~~~
make -f Makefile.MAPREDUCE
~~~~

When compiling the MapReduce version of LVB, the MRMPI library may need to be recompiled to work with some versions of the openMPI library. This can be achieved by:

~~~
cd libs/mrmpi/mrmpi-7Apr14/src/
make clean-all
make mpicc
~~~ 

Once compiled, you can ensure LVB will run smoothly on your machine by running the 44 tests located within the LVB test suite:

Serial array version:
~~~~
make test
~~~~

Hash version:
~~~~
make -f Makefile.HASH test
~~~~

MapReduce version:
~~~~
make -f Makefile.MAPREDUCE test
~~~~

Should any test fail, this may indicate that LVB may not work as intended on your machine.

# Tutorial

# Command-line Options

# Development

LVB has been in active development since 2003.

***Collaborators***

Current:
* Daniel Barker
* Joseph Guscott

Previous:
* Chang Sik Kim
* Chris Wood
* Fernando Guntoro
* Martyn Winn
* Maximilian Strobl
* Miguel Pinheiro

***Releases***

* LVB 3.0 (July 2014)
* LVB 3.1 (July 2014)
* LVB 3.2 (April 2015)
* LVB 3.3 (May 2015)
* LVB 3.4 (October 2015)
* LVB 3.5 (February 2019)

***References***

If you use LVB. please cite the following paper:

* Barker, D., 2004. LVB: parsimony and simulated annealing in the search for phylogenetic trees. Bioinformatics (Oxford, England), 20(2), pp.274-275. https://doi.org/10.1093/bioinformatics/btg402 

Other selected published work:

* Strobl, M.A. and Barker, D., 2016. On simulated annealing phase transitions in phylogeny reconstruction. Molecular phylogenetics and evolution, 101, pp.46-55. https://dx.doi.org/10.1016/j.ympev.2016.05.001
* Barker, D. 1999. Simulated annealing in the Search for Phylogenetic Trees. PhD Thesis, University of Edinburgh. [http](https://hdl.handle.net/1842/10326)[s](https://hdl.handle.net/1842/10326)[://hdl.handle.net/1842/10326](https://hdl.handle.net/1842/10326)

# Acknowledgements

Most of the above documentation for infile is taken from the PHYLIP manual. We wish to thank Joe Felsenstein for making PHYLIP freely available [(Felsenstein 1993)](https://evolution.genetics.washington.edu/phylip.html).

# Licence

(c) Copyright 2003-2012 by Daniel Barker.  
(c) Copyright 2013, 2014 by Daniel Barker and Maximilian Strobl.  
(c) Copyright 2014 by Daniel Barker, Miguel Pinheiro and Maximilian Strobl.  
(c) Copyright 2015 by Daniel Barker, Miguel Pinheiro, Maximilian Strobl
and Chris Wood.  
(c) Copyright 2019 by Daniel Barker, Miguel Pinheiro, Joseph Guscott,
Fernando Guntoro, Maximilian Strobl and Chris Wood.  
(c) Copyright 2022 by Joseph Guscott, Daniel Barker, Miguel Pinheiro,
Chang Sik Kim, Fernando Guntoro, Maximilian Strobl, Chris Wood
and Martyn Winn.

All rights reserved.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

1. Redistributions of source code must retain the above copyright notice, this
list of conditions and the following disclaimer.

2. Redistributions in binary form must reproduce the above copyright notice,
this list of conditions and the following disclaimer in the documentation
and/or other materials provided with the distribution.

3. Neither the name of the copyright holder nor the names of its contributors
may be used to endorse or promote products derived from this software without
specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND
ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED
WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE
DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT HOLDER OR CONTRIBUTORS BE LIABLE
FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.
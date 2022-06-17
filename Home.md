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

Hash version (recommended):
~~~~
make -f Makefile.HASH
~~~~

Array-based version:
~~~~
make
~~~~

MapReduce version (requires MPI)  
When compiling the MapReduce version of LVB, the MRMPI library may need to be recompiled to work with some versions of the openMPI library. This can be achieved by carrying out the following:
~~~
cd libs/mrmpi/mrmpi-7Apr14/src/
make clean-all
make mpicc
cd ../../../../
make -f Makefile.MAPREDUCE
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

# Command-line Options

***Help***

For help with command-line options, type

~~~
./lvb -?
~~~

or

~~~
./lvb -h
~~~

***Branch-Swapping Algorithm Selection***

LVB has three branch-swapping algorithms for updating the current phylogenetic tree during its heuristic search. The first algorithm (-a0) utilises branch-swapping algorithms in an alternating procedure, interchanging between nearest-neighbour interchange (NNI) and subtree pruning-regrafting (SPR) for any given number of iterations as a method of refining topologies in a hill-climbing methodology (default). The second algorithm (-a1) incorporates tree bisection-reconnection (TBR) into the iterative alternating procedure of algorithm one (SEQ_TNS). The third algorithm (-a2) operates a self-learning approach whereby branch-swapping algorithms are selected based on previous success/failures at identifying more parsimonious phylogenies (PBS).

Default,

~~~
./lvb -a0 
~~~

SEQ-TNS,

~~~
./lvb -a1
~~~

PBS,

~~~
./lvb -a2
~~~

***Cooling Schedule***

There are two types of cooling schedule. ‘Geometric’ (g) causes LVB to run rapidly and usually gives results of good quality. (In the simulated annealing heuristic search, the relationship between one level of the ‘temperature’ and the next is set to exponential decay.) This is the default. ‘Linear’ (l) causes LVB to run more slowly and may give results of even better quality. (The relation between one level of the ‘temperature’ and the next is set to linear decrease.)

Default (geometric),

~~~
./lvb -c g 
~~~

linear,

~~~
./lvb -c l
~~~

***Input File***

The default input file name for the MSA is infile,

~~~
./lvb -i infile
~~~

but it is possible to define another name.

~~~
./lvb -i <InputFileName>
~~~

***Multiple Sequence Alignment Format*** 

LVB can read matrices in PHYLIP 3.6 interleaved, PHYLIP 3.6 sequential, FASTA, Nexus, and Clustal format.
Use this option to specify what format your data is [phylip|fasta|nexus|clustal].

Default is phylip,

~~~
./lvb -f phylip
~~~

fasta

~~~
./lvb -f fasta
~~~

nexus

~~~
./lvb -f nexus
~~~

clustal

~~~
./lvb -f clustal
~~~

***Outtree***

The output file contains the most parsimonious tree or trees found. Trees are displayed using a subset of the ‘Newick standard’ tree format. This is accepted by many other programs. The default file name is outtree.

Default,

~~~
./lvb -o outtree
~~~

but it is possible to define another name.

~~~
./lvb -o <OuttreeFileName>
~~~

***Threading***

LVB allows the use of multiple threads, which can make it run faster on a multi-core computer. The number of threads is adjusted internally to suit your data, and may be fewer than requested. The default is to use one thread, however more can be used by

~~~
./lvb -p <NumOfThreads>
~~~

***Random Number Seed***

Is it possible to pass the seed number, but by default value is taken from the system clock and hence will vary from one analysis to the next, changing every second. The default is usually appropriate. However, if several instances of LVB are being launched simultaneously, for example on a computer cluster, specifying a unique seed for each instance is preferable. The seed must be an integer in the range 0 to 900000000, inclusive.

~~~
./lvb -s <seed>
~~~

***Trees***

The number of trees to save during the search. Once the limit is reached, LVB will output trees found so far, and halt. These trees should not be considered a final result. Rather, the option may be used as a last-resort measure, to prevent LVB exhausting the RAM or address space on your computer.
The default is to save all trees (no limit).

~~~
./lvb -t <NumOfTrees>
~~~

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

[***Releases***](https://github.com/phylolvb/lvb/wiki/Releases)

***References***

If you use LVB, please cite the following paper:

* Barker, D., 2004. LVB: parsimony and simulated annealing in the search for phylogenetic trees. Bioinformatics (Oxford, England), 20(2), pp.274-275. https://doi.org/10.1093/bioinformatics/btg402 

Other selected published work:

* Strobl, M.A. and Barker, D., 2016. On simulated annealing phase transitions in phylogeny reconstruction. Molecular phylogenetics and evolution, 101, pp.46-55. https://dx.doi.org/10.1016/j.ympev.2016.05.001
* Barker, D. 1999. Simulated annealing in the Search for Phylogenetic Trees. PhD Thesis, University of Edinburgh. [http](https://hdl.handle.net/1842/10326)[s](https://hdl.handle.net/1842/10326)[://hdl.handle.net/1842/10326](https://hdl.handle.net/1842/10326)

# Acknowledgements

Some parts of the test suite use input files from the PHYLIP manual. We wish to thank Joe Felsenstein for making PHYLIP freely available [(Felsenstein 1993)](https://evolution.genetics.washington.edu/phylip.html).

# License

***LVB***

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

***The MRMPI library is distributed under the BSD license***

Program: MapReduce-MPI (MR-MPI) Library

Copyright (2009) Sandia Corporation.  Under the terms of Contract
DE-AC04-94AL85000 with Sandia Corporation, the U.S. Government retains
certain rights in this software.

Redistribution and use in source and binary forms, with or without
modification, are permitted provided that the following conditions are met:

* Redistributions of source code must retain the above copyright notice,
  this list of conditions and the following disclaimer.

* Redistributions in binary form must reproduce the above copyright notice,
  this list of conditions and the following disclaimer in the documentation
  and/or other materials provided with the distribution.

* Neither the name of Sandia Corporation nor the names of contributors
  to this software may be used to endorse or promote products derived
  from this software without specific prior written permission.

THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS ``AS IS''
AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE
IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE
ARE DISCLAIMED. IN NO EVENT SHALL THE AUTHORS OR CONTRIBUTORS BE LIABLE FOR
ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL
DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR
SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER
CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY,
OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE
OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

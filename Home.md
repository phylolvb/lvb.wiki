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

Help (-? or -h)

For help type:

lvb -?

Algorithm Selection (-a)

LVB has three algorithms for updating the current phylogenetic tree during its heuristic search. The first algorithm (-a0) utilises branch-swapping algorithms in an alternating procedure, interchanging between nearest-neighbour interchange (NNI) and subtree pruning-regrafting (SPR) for any given number of iterations as a method of refining topologies in a hill-climbing methodology. The second algorithm (-a1) incorporates tree bisection-reconnection (TBR) into the iterative alternating procedure of algorithm one. The third algorithm (-a2) operates a self-learning approach whereby branch-swapping algorithms are selected based on previous success/failures at identifying more parsimonious phylogenies.


The default is algorithm -a0 (NNI + SPR)


Example. Select the NNI + SPR + TBR algorithm:


lvb -a2


Cooling Schedule (-c)
There are two types of cooling schedule. ‘Geometric’ (g) causes LVB to run rapidly and usually gives results of good quality. (In the simulated annealing heuristic search, the relationship between one level of the ‘temperature’ and the next is set to exponential decay.) This is the default. ‘Linear’ (l) causes LVB to run more slowly and may give results of even better quality. (The relation between one level of the ‘temperature’ and the next is set to linear decrease.)

Example. The following sets the cooling schedule to linear:

lvb -c l

Input File (-i)

The default input file name for the MSA is infile, but it is possible to define another name.
Example. Use the file alignment.phy as input:

lvb -i alignment.phy

See also ‘Data matrix format (-f)’.

Data Matrix Format (-f)

LVB can read matrices in PHYLIP 3.6 interleaved, PHYLIP 3.6 sequential, FASTA, Nexus, MSF and Clustal format.
Use this option to specify what format your data is [phylip|fasta|nexus|msf|clustal].
The default is phylip.

Example. The following specifies the input is in Fasta format:

lvb -f fasta

See also ‘Input file name (-i)’.

Note on format

The simplest type of data matrix in PHYLIP 3.6 format looks something like this:

 6 13

Archaeopt CGATGCTTAC CGC

HesperorniCGTTACTCGT TGT

BaluchitheTAATGTTAAT TGT

B. virginiTAATGTTCGT TGT

BrontosaurCAAAACCCAT CAT

B.subtilisGGCAGCCAAT CAC

The first line of the input file contains the number of sequences and the number of characters (sites). These are in free format, separated by blanks. The information for each sequence follows, starting with a ten-character sequence name (which can include blanks and a limited set of punctuation marks), and continuing with the characters for that sequence.

The name should come right at the start of the line, without any preceding blanks or tabs. It should be ten characters in length, filled out to the full ten characters by trailing blanks if shorter. Any printable ASCII character is allowed in the name, except for parentheses ‘(’ and ‘)’, square brackets ‘[’ and ‘]’, colon ‘:’, semicolon ‘;’ and comma ‘,’. If you forget to extend the names to ten characters in length by blanks, an error message will result.

The biological characters (bases or gaps) are each a single ASCII character, sometimes separated by blanks.

The sequences can continue over multiple lines. When this is done the sequences must be either in interleaved format or sequential format. In sequential format, all of one sequence is given, possibly on multiple lines, before the next starts. In interleaved format the first part of the file should contain the first part of each of the sequences, then possibly a line containing nothing but a carriage-return character, then the second part of each sequence, and so on. Only the first parts of the sequences should be preceded by names. The name must be on the same line as the first character of the data for that sequence. Here is a hypothetical example of the interleaved format:

 5 42

Turkey    AAGCTNGGGC ATTTCAGGGT

Salmo gairAAGCCTTGGC AGTGCAGGGT

H. SapiensACCGGTTGGC CGTTCAGGGT

Chimp     AAACCCTTGC CGTTACGCTT

Gorilla   AAACCCTTGC CGGTACGCTT

GAGCCCGGGC AATACAGGGT AT

GAGCCGTGGC CGGGCACGGT AT

ACAGGTTGGC CGTTCAGGGT AA

AAACCGAGGC CGGGACACTC AT

AAACCATTGC CGGTACGCTT AA

while in a sequential format the same sequences would be:

 5 42

Turkey    AAGCTNGGGC ATTTCAGGGT

GAGCCCGGGC AATACAGGGT AT

Salmo gairAAGCCTTGGC AGTGCAGGGT

GAGCCGTGGC CGGGCACGGT AT

H. SapiensACCGGTTGGC CGTTCAGGGT

ACAGGTTGGC CGTTCAGGGT AA

Chimp     AAACCCTTGC CGTTACGCTT

AAACCGAGGC CGGGACACTC AT

Gorilla   AAACCCTTGC CGGTACGCTT

AAACCATTGC CGGTACGCTT AA

If each sequence only occupies one line in the matrix file, there is no difference between sequential and interleaved format and LVB can read the file in either way. Other than this special case, it is important not to read an interleaved matrix as sequential or a sequential matrix as interleaved. A BAD BASE error message often indicates that the wrong format has been specified.

Note that a portion of a sequence like this:

300 AAGCGTGAAC GTTGTACTAA TRCAG

is perfectly legal, assuming that the sequence name has gone before and is filled out to full length by blanks. The above digits and blanks will be ignored, the sequence being taken as starting at the first base symbol (in this case an A). This should enable you to use the output from many multiple-sequence alignment programs with only minimal editing.

LVB may have difficulties with spaces at the end of lines. The symptoms of this problem are that LVB complains about a BAD BASE, and you can find no other cause for this complaint. The problem may be avoided by deleting any spaces at the end of lines.

In interleaved format, the present version of LVB may sometimes have difficulties with the blank lines between groups of lines, and if so you might want to retype those lines, making sure that they have only a carriage-return and no blank characters on them, or you may perhaps have to eliminate them. The symptoms of this problem are that LVB complains that the sequences are not properly aligned, and you can find no other cause for this complaint.
Bases. The sequences may contain A’s, G’s, C’s and T’s (or U’s, which LVB treats as equivalent to T’s). Each ASCII character in the sequence must be one of the letters A, B, C, D, G, H, K, M, N, R, S, T, U, V, W, X, Y, ?, or - (a period is not allowed, because it is used in different senses in different programs). Blanks will be ignored, and so will numerical digits.

These characters can be either upper or lower case, because the algorithms convert all input characters to upper case (which is how they are treated). The characters constitute the IUPAC (IUB) nucleic acid code plus some slight extensions. They enable input of nucleic acid sequences taking full account of any ambiguities in the sequence.

Symbol:	Meaning:    
                           
A	Adenine

G	Guanine

C	Cytosine

T	Thymine

U	Uracil (treated as T by LVB)

Y	pYrimidine (C or T)

R	puRine (A or G)

W	‘Weak’ (A or T)

S	‘Strong’ (C or G)

K	‘Keto’ (T or G)

M	‘aMino’ (C or A)

B	not A (C or G or T)

D	not C (A or G or T)

H	not G (A or C or T)

V	not T (A or C or G)

N	aNy base (A or C or G or T)

X	any base (A or C or G or T)

?	unknown (A or C or G or T)

-	unknown (A or C or G or T)

Outtree (-o)

Without bootstrapping, the output file contains the most parsimonious tree or trees found. With bootstrapping, the output file contains one most parsimonious tree found for each replicate.

Trees use a subset of the ‘Newick standard’ tree format. This is accepted by many other programs.

Trees may be converted to graphics files using the drawtree program of the PHYLIP package. They may also be viewed and printed using the separate program, Mesquite.

Without bootstrapping, if more than one equally parsimonious tree is found, these may be combined in various ways using consense in the PHYLIP package. With bootstrapping, consense is useful to generate the majority rule consensus tree.

Output trees are unrooted, and branch lengths are not given. Some software (e.g. Mesquite) will display these trees as if they are rooted, but the default root position is entirely arbitrary. It must not be regarded as biologically meaningful.

Trees may be rooted in the retree program of the PHYLIP package. Trees may also be rooted, and branch lengths (under various models of character state change) may be obtained by importing the data matrix and tree into Mesquite.

The default file name is outtree.

Example. Output to a file named trees.phy:

lvb -o trees.phy

Threading (-p)

LVB allows the use of multiple threads, which can make it run faster on a multi-core computer. The number of threads is adjusted internally to suit your data, and may be fewer than requested. The default is to use one thread.

Example. Run LVB using two threads:

lvb -p 2

Random Number Seed (-s)

Is it possible to pass the seed number, but by default value is taken from the system clock and hence will vary from one analysis to the next, changing every second. The default is usually appropriate. However, if several instances of LVB are being launched simultaneously, for example on a computer cluster, specifying a unique seed for each instance is preferable. The seed must be an integer in the range 0 to 900000000, inclusive.
Example. The following sets the random number seed to 1039960:

lvb -s 1039960

Trees (-t)

The number of trees to save during the search. Once the limit is reached, LVB will output trees found so far, and halt. These trees should not be considered a final result. Rather, the option may be used as a last-resort measure, to prevent LVB exhausting the RAM or address space on your computer.
The default is to save all trees (no limit).


Verbose (-v)

Run LVB verbosely to produce a log file with information regarding to each individual iteration (iteration, branch-swapping algorithm, length etc). For most users, this will not be helpful.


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
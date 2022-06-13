***Downloading source code:***

~~~~
git clone https://github.com/phylolvb/lvb 
~~~~

***Building LVB:***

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

---

Version History
---
***4.0***\
Currently under development

***3.5***\
*February 2019*\
This update enabled LVB to carry out TBR branch-swapping, in addition to the already previously implemented NNI and SPR. It also saw some development to algorithms that tried to identify the most advantageous combinations in which to run the different branch-swapping procedures. Other changes included refinement of the simulated annealing starting temperature, more detailed output statistics, and removal of the MSF input format, bootstrapping and weighting.   

---

Publications
---

- Strobl, M.A. and Barker, D., 2016. On simulated annealing phase transitions in phylogeny reconstruction. Molecular phylogenetics and evolution, 101, pp.46-55.\
DOI: [*10.1016/j.ympev.2016.05.001*](https://www.sciencedirect.com/science/article/pii/S1055790316300823?via%3Dihub)


- Barker, D., 2004. LVB: parsimony and simulated annealing in the search for phylogenetic trees. Bioinformatics, 20(2), pp.274-275.\
DOI: [*10.1093/bioinformatics/btg402*](https://academic.oup.com/bioinformatics/article/20/2/274/204936)

---
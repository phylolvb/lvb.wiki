This wiki guide relates to LVB 4.0 (June 2022)

#### ***Downloading source code***

~~~~
git clone https://github.com/phylolvb/lvb 
~~~~

#### ***Compiling LVB***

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

When compiling the MapReduce version of LVB, the MRMPI library may need to be recompiled to work with some versions of the openMPI library. The can be achieved by:

~~~
cd libs/mrmpi/mrmpi-7Apr14/src/
make clean-all
make mpicc
cd ../../../../
make -f Makefile.MAPREDUCE 
~~~ 

[Command-Line Options](https://github.com/phylolvb/lvb/wiki/Command-Line-Options)

[Support](https://github.com/phylolvb/lvb/wiki/Support)

[Acknowledgements](https://github.com/phylolvb/lvb/wiki/Acknowledgements)
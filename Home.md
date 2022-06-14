This wiki guide relates to LVB 4.0 (June 2022)



#### ***Getting Started***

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

When compiling the MapReduce version of LVB, the MRMPI library may need to be recompiled to work with some versions of the openMPI library. The can be achieved by:

~~~
cd libs/mrmpi/mrmpi-7Apr14/src/
make clean-all
make mpicc
~~~ 


Alternatively, the latest stable version can be downloaded and compiled:

* [LVB.3.5.tar.gz](https://github.com/phylolvb/lvb/archive/refs/tags/3.5.tar.gz)

[Command-Line Options](https://github.com/phylolvb/lvb/wiki/Command-Line-Options)

[Support](https://github.com/phylolvb/lvb/wiki/Support)

[Acknowledgements](https://github.com/phylolvb/lvb/wiki/Acknowledgements)
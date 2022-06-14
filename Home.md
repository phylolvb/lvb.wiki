This wiki guide relates to LVB 4.0 (June 2022)



Getting Started
---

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

---

[Command-Line Options](https://github.com/phylolvb/lvb/wiki/Command-Line-Options)

[Support](https://github.com/phylolvb/lvb/wiki/Support)

[Acknowledgements](https://github.com/phylolvb/lvb/wiki/Acknowledgements)
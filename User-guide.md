_frads_ provides the users with a series of command-line tools along with the library they use on the backend. A user can use the command-line tools direct to complete most of the day-to-day simulation routines; she can also use the library functions to build customized workflows. Because the command-line tools use the _frads_ library, they also serve as examples of using the library.

## Command-line tools
### mrad
mrad is the executive program that is similar to *rad* program you can find in Radiance for matrix-based simulation.

Because the configuration file will be slightly more complicated than a *.rif* file that *rad* uses, a default *run.cfg* file can be generated using a **default file structure** from where the command is executed:
```
mrad.py init
```
A *run.cfg* file will be generated as a result. The configuration file can then be opened and modified accordingly. The configuration file is essentially a Python *dictionary* that can be parsed with Python configparser standard library.

Once done, use
```
mrad.py run
```
to commence the simulation.

If you would like to run the simulation using a specific configuration file that you have made separately, e.g. room.cfg, use:
```shell
mrad.py run room.cfg
```
### eprad
### genmtx
### genfmtx

## Using _frads_ as a library
A Radiance model is made of primitives defining the building geometries and their materials.

A Radiance primitive in frads is a dictionary comprised of the following items:
1. modifier
1. type
1. identifier
1. string arguments
1. integer argument
1. real arguments

A primitive can be constructed by loading a primitive

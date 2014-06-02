## Available addons

* [Mini Hello World addon](https://github.com/msoeken/revkit-addon-mini)
* [RevLib benchmarks](https://github.com/msoeken/revkit-addon-revlib)
* [Algorithms based on formal methods](https://github.com/msoeken/revkit-addon-formal) (so far exact synthesis)
* [Python bindings](https://github.com/msoeken/revkit-addon-python-bindings) (currently broken)

## Planned addons

* Command line tools for algorithms (python and maybe also C++)
* RevKit GUI
* Development module with helper scripts to add new algorithms and example programs
* Addon management
* SyReC
* Quantum circuits and algorithms
* Documentation

## Install with custom boost

Download boost and install it in some folder called `boost-root`. Then build RevKit with

> BOOST_ROOT=boost-root cmake ..

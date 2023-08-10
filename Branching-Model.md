The Infineon forks follows the same [workflow](https://github.com/micropython/micropython/wiki/DevelWorkflow) as the official repository, and it is intended to be a mere copy of the micropython/master in the long term.

Additional branches are made available in order to support early stages of the PSoC6 port development, and clustering future maintenance contribution prior final merge into the MicroPython upstream repository. 

To provide that functionality, the following permanent branches are implemented:

- [`master`](https://github.com/jaenrig-ifx/micropython/tree/master) :
 1 to 1 copy of the [`micropython/master`](https://github.com/micropython/micropython/tree/master). Daily synched with [`micropython/master`](https://github.com/micropython/micropython/tree/master) branch.
- [`ports-psoc6-main`](https://github.com/Infineon/micropython/tree/ports-psoc6-main) : 
Any Infineon PSoC6 port contribution prior PR to upstream. [`micropython/master`](https://github.com/micropython/micropython/tree/master) is daily rebased into this branch.
- [`ports-psoc6-ifx`](https://github.com/Infineon/micropython/tree/ports-psoc6-ifx) : 
[`ports-psoc6-main`](https://github.com/Infineon/micropython/tree/ports-psoc6-main) branch patched including supporting synch workflows and other irrelevant changes in the official project. [`ports-psoc6-main`](https://github.com/Infineon/micropython/tree/ports-psoc6-main) is daily rebased into this branch.
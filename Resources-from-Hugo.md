On the linux servers, CMC provides documentation for the circuit characterization tool Liberate at:

```
/CMC/tools/cadence/LIBERATE18.10.293_lnx86/doc/liberate
```

Once we gain access to it, there will be a lot of good resources at [Cadence Support](https://support.cadence.com/apex/HomePage). This includes Rapid Adoption Kits (RAKs) which have a lot of good examples and tutorials. 

If we end up working on optimizing larger (multi-gate) circuits, [this website](https://web.eecs.umich.edu/~jhayes/iscas.restore/benchmark.html) has a lot of standard netlists that can be used for characterization (adders, ALUs, etc.). This [stack exchange post](https://electronics.stackexchange.com/questions/20732/what-is-iscas85-benchmark) has more information.

There are some open-source synthesis tools (translating Verilog to netlists), such as [ABC](https://people.eecs.berkeley.edu/~alanmi/abc/), and [yosys](http://www.clifford.at/yosys/). I don't know we will use these but they could be useful. 

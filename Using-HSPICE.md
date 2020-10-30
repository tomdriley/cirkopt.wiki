This page assumes you have full access to the linux servers and are already setup. For more information, see [getting started on linux](https://github.com/thrile/cirkopt/wiki/Getting-started-on-linux)

To setup the environment to use HSPICE Q-2020.03 source the following script:

```
source /CMC/scripts/synopsys.hspice.2020.03.csh
```

You can verify that it worked by verifying the HSPICE version:

```
hspice -v
```

which should return:

```
[tdriley@iccad1 ~/hspice_test]$ hspice -v
Using: /CMC/tools/synopsys/hspice_vQ-2020.03/hspice/Q-2020.03/hspice/linux64/hspice -v
  HSPICE Version Q-2020.03 linux64 (build id: 6181658; build date: Mar  8 2020 19:22:14)

  Copyright (c) 1986 - 2020 by Synopsys, Inc. All Rights Reserved.
```
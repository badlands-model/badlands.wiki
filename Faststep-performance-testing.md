Testing:

    faststep 9bc035ff213c0513c98a592fffe6423a4eaeb72f
    master ac542611a58c917cb916e288744e1502065eb232

Faststep at this stage is mostly Python and has not been profiled; we're checking for correctness, not performance. All single core on bgh6.

| Test | Years | FORTRAN time | Faststep time | Faststep limitation reason | Results correct? | Faststep problems |
| --- | --- | --- | --- | --- | --- | --- |
| crater | 50000 | 201.58, 196.36 | 220.66 | hillslope CFL |  | needs profiling |
| delta | 150000 | 92.20 |     |     |   | |
| etopo |     |     |     |     |   | |
| flexure |     |     |     |     |   | |
| HRtest |     |     |     |     |   | |
| mountain |     |     |     |     |   | |
| strikeslip |     |     |     |     |   | |

Testing:

    faststep 9bc035ff213c0513c98a592fffe6423a4eaeb72f
    master ac542611a58c917cb916e288744e1502065eb232

Faststep at this stage is mostly Python and has not been profiled; we're checking for correctness, not performance. All single core on bgh6.

| Test | Years | FORTRAN time | FS time | FS limitation reason | FS dt | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| crater | 50000 | 202, 196 | 221 | hillslope CFL | 70 | FS erosion rate is slow |
| delta | 150000 | 92 | 571 | hillslope CFL | 250 | FS reports undersea sediment discards. FS edges more ragged than FORTRAN.
 |
| etopo | 20000 | 252 | 20 | hillslope CFL | 3125 | FS reports undersea sediment discards. FS slower erosion/deposition. |
| flexure | 200000 | 46 | 85 | hillslope CFL | 6250 | FS reports undersea sediment discards. FS edges more ragged than FORTRAN. |
| HRtest | 100 | 385 | 449 | display interval (20->96) | 20 | |
| mountain | 10000000 | 32 | 30 | flow CFL | 5600 | |
| strikeslip | 50000 | 109 | 672 | hillslope CFL | 2.8/50/500 (display) | FS tiny hillslope CFL? Limited by display at the end. FS less erosion/deposition around break edge. |

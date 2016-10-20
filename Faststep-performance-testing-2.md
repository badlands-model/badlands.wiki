Testing:

    faststep 501a2339084f41b785b8205f761309b4e0603e90
    master ac542611a58c917cb916e288744e1502065eb232

Faststep at this stage is mostly Python and has not been profiled; we're checking for correctness, not performance. All single core on bgh6.

Since 'testing 1', there have been  improvements to the undersea deposition algorithm. It is more accurate and discards far less.

| Test | Years | FORTRAN time | FS time | FS limitation reason | FS dt | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| crater | 50000 |196 | 212 | hillslope CFL | 77 | |
| delta | 150000 | 92 | 1125 | hillslope CFL | 250 | |
| etopo | 20000 | 252 | 35 | hillslope/display | 1875/3125 | undersea discards. erosion/depo rate differs significantly (probably due to discards) |
| flexure | 200000 | 46 | ?? | hillslope CFL | 6250 | catchment_capacity assertion failure |
| HRtest | 100 | 385 | 515 | display interval | 20 | |
| mountain | 10000000 | 32 | 34 | flow CFL | 5500 | |
| strikeslip | 50000 | 109 | 200| hillslope CFL | 50 | much less deposition at break point? |

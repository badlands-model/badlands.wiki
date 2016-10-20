Testing:

    faststep 063b1286ecd573300f6f9ff3a61e10f2b264832a
    master ac542611a58c917cb916e288744e1502065eb232

Faststep at this stage is mostly Python and has not been profiled; we're checking for correctness, not performance. All single core on bgh6.

Since 'testing 1', there have been  improvements to the undersea deposition algorithm. It is more accurate and discards far less.

| Test | Years | FORTRAN time | FS time | FS limitation reason | FS dt | Notes |
| --- | --- | --- | --- | --- | --- | --- | --- |
| crater | 50000 |196 | 
| delta | 150000 | 92 | 
| etopo | 20000 | 252 | 
| flexure | 200000 | 46 | 
| HRtest | 100 | 385 | 
| mountain | 10000000 | 32 | 
| strikeslip | 50000 | 109 | 

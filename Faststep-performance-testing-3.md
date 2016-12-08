Testing:

    faststep 501a2339084f41b785b8205f761309b4e0603e90
    master ac542611a58c917cb916e288744e1502065eb232

Faststep at this stage is mostly Python and has not been profiled; we're checking for correctness, not performance. All single core on tyler.

Since 'testing 2', the undersea deposition algorithm has been replaced with a diffusion/spreading model. It's faster and has less large-timestep related artifacts.

| Test | Years | FS limitation reason | FS dt | Notes |
| --- | --- | --- | --- | --- |
| crater | 50000 | | | |
| delta | 150000 | | | |
| etopo | 20000 | | | |
| flexure | 200000 | | | |
| HRtest | 100 | | | |
| mountain | 10000000 | | | |
| strikeslip | 50000 | | | |

```
@article{ jensen,
    author      = {Mikkel T. Jensen},
    title       = {Reducing the Run-time Complexity of Multiobjective {EA}s:
                   The {NSGA}-{II} and Other Algorithms},
    journal     = {IEEE Transactions on Evolutionary Computation},
    volume      = {7},
    number      = {5},
    year        = {2003},
    pages       = {503-515},
    publisher   = {IEEE Press},
    langid      = {english}
}

@inproceedings{ fortin,
    author      = {Fortin, F{\'e}lix-Antoine and Grenier, Simon and Parizeau, Marc},
    title       = {Generalizing the Improved Run-time Complexity Algorithm for Non-dominated Sorting},
    booktitle   = {Proceedings of Genetic and Evolutionary Computation Conference},
    year        = {2013},
    pages       = {615-622},
    publisher   = {ACM},
    langid      = {english}
}

@incollection{ buzdalov,
    author      = {Maxim Buzdalov and Anatoly Shalyto},
    title       = {A Provably Asymptotically Fast Version of the Generalized Jensen Algorithm
                   for Non-Dominated Sorting},
    booktitle   = {Parallel Problem Solving from Nature -- {PPSN} {XIII}},
    series      = {Lecture Notes in Computer Science},
    number      = {8672},
    year        = {2014},
    pages       = {528-537},
    publisher   = {Springer},
    langid      = {english}
}

```

How to get an instance:

* [JensenFortinBuzdalov](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/JensenFortinBuzdalov.java
)`.getRedBlackTreeSweepImplementation()` -- returns an implementation of the principles from all three works, which uses red-black trees in sweep-line subroutines. The memory complexity is O(MN), the worst-case running time complexity is O(min(MN^2), N (log N)^(M - 1)).
* [JensenFortinBuzdalov](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/JensenFortinBuzdalov.java
)`.getFenwickSweepImplementation()` -- same as above, but with Fenwick tree for sweep-lines. This is always slower than the previous one.
* [JensenFortinBuzdalov](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/JensenFortinBuzdalov.java
)`.getRedBlackTreeSweepHybridImplementation()` -- returns a hybrid implementation, which works as the red-black tree implementation, but switches to linear-memory fast non-dominated sorting on small enough subproblems. This version works much faster than the simple red-black-tree implementation at M>2, and is currently the fastest available algorithm. The memory requirements are O(MN), and no meaningful upper bounds are known other than O(min(MN^2), N (log N)^(M - 1)).

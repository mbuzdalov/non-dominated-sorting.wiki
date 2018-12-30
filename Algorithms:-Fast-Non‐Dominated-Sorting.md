```
@article{ nsga-ii,
    author      = {Kalyanmoy Deb and Amrit Pratap
                   and Sameer Agarwal and T. Meyarivan},
    title       = {A Fast and Elitist Multi-Objective Genetic Algorithm:
                   {NSGA}-{II}},
    journal     = {IEEE Transactions on Evolutionary Computation},
    year        = {2002},
    volume      = {6},
    number      = {2},
    pages       = {182-197},
    publisher   = {IEEE Press},
    langid      = {english}
}
```

How to get an instance:

* [FastNonDominatedSorting](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/FastNonDominatedSorting.java
)`.getOriginalVersion()` -- returns a close-to-original implementation with O(MN^2) worst-case running time and O(N^2) memory. Every possible objective comparison is done exactly once.
* [FastNonDominatedSorting](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/FastNonDominatedSorting.java
)`.getLinearMemoryImplementation()` -- returns an implementation with O(MN^2) worst-case running time and O(N) memory. The currently available implementation sorts all points lexicographically and then compares each point with each preceding one that has a non-smaller rank. This is very similar to the ENS family except that no rank-based partitioning is done. This version seems to work faster than the original version except for very small numbers of points.
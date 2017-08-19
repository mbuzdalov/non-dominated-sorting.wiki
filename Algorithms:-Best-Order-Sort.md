```
@inproceedings{ best-order-sort-gecco,
    author      = {Proteek Chandan Roy and Md. Monirul Islam and Kalyanmoy Deb},
    title       = {Best Order Sort: A New Algorithm to Non-dominated Sorting
                   for Evolutionary Multi-objective Optimization},
    booktitle   = {Proceedings of the Genetic and Evolutionary Computation Conference Companion},
    year        = {2016},
    pages       = {1113-1120},
    publisher   = {ACM},
    langid      = {english}
}
```

How to get an instance:
* [BestOrderSort](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/BestOrderSort.java
)`.getProteekImplementation()` -- returns an implementation which is directly based on [Proteek's code](https://github.com/Proteek/Best-Order-Sort) with necessary interface adaptations and removing the special case for M=2.
* [BestOrderSort](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/BestOrderSort.java
)`.getImprovedImplementation()` -- returns the same ideas reimplemented from scratch (with some more care about getting rid of objectives which are not necessary), which brought a steady 1.5x speedup.

Both implementations require O(MN) memory and have worst-case running time complexity O(MN^2). However, these algorithms are **very** fast, especially in medium dimensions, small numbers of fronts and less than 10^5 points.

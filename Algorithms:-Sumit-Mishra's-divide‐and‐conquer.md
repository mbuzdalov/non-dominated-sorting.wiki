```
@inproceedings{ dncs-cec2016,
    author      = {Sumit Mishra and Sriparna Saha and Samrat Mondal},
    title       = {Divide and Conquer Based Non-dominated Sorting
                   for Parallel Environment},
    booktitle   = {Proceedings of Congress on Evolutionary Computation},
    year        = {2016},
    pages       = {4297-4304},
    publisher   = {IEEE},
    langid      = {english}
}
```

How to get an instance:
* [SumitMishraDivideConquer](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/SumitMishraDivideConquer.java
)`.getSumitImplementation(boolean useBinarySearch, boolean useGammaHeuristic)` -- returns an optimized version of the original implementation of Sumit Mishra. The `useBinarySearch` parameter switches BS versions instead of SS. The `useGammaHeuristic` parameter switches on the heuristic which aims at reducing the number of comparisons. The worst-case running time complexity is O(MN^2).
* [SumitMishraDivideConquer](
https://github.com/mbuzdalov/non-dominated-sorting/blob/master/implementations/src/main/java/ru/ifmo/nds/SumitMishraDivideConquer.java
)`.getAlternativeImplementation(boolean useBinarySearch)` -- returns an alternative implementation based on lower-level data structures. There is no `useGammaHeuristics` as a superset of this heuristic is implemented here (e.g. we ignore all individuals we merged from the current front, not only the ones from the last tested front). The worst-case complexity is also O(MN^2).

From existing benchmarks, it can be derived that `useBinarySearch = false` and `useGammaHeuristic = true` parameters
perform best in practice for the original implementation. The gamma heuristic seems to always improve the running time. The alternative implementation is always better when the same value of `useBinarySearch`, and it seems to be multiple times faster than the very original implementation of Sumit Mishra.
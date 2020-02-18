Our Normalizer pass sequence is derived using an ``black-box'' AutoTuner, which makes tuning decisions
based on the computations oblivious of the contents of the candidate IR programs. Guided by a user-provided scoring function of the final
result, they sample the parameter space to find the best parameter configuration. 
Internally, they adopt stochastic algorithms or genetic algorithms as the search strategy.

It would be useful to learn a pair of IR patterns which a particular pass-sequence is able
to normalize to isomorphic graphs. This knowledge could be used to normalize other similar patterns within or
across programs.  We believe that such a learning-based Normalization, at the granularity of IR-patterns, 
pairs very well with the iterative pruning based \matcher discussed above, where we look to pair of 
subgraphs which could be normalized using previously learned pass-sequence to isomorphic subgraphs and 
hence can be pruned away resulting in a smaller and much simpler residual graph.  
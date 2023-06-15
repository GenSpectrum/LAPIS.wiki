Pango lineage names inherit the hierarchical nature of genetic lineages. For example, `B.1.1` is a sub-lineage of `B.1`. More information about the pango nomenclature can be found on the website of the [Pango network](https://www.pango.network/).

Any column of type `pangoLineage` can be filtered for a very specific lineage but also to include its sub-lineages. To include sub-lineages, add a * at the end. For example, writing `B.1.351` will only give samples of B.1.351. Writing `B.1.351*` or `B.1.351.*` (there is no difference between these two options) will return `B.1.351`, `B.1.351.1`, `B.1.351.2`, etc.

An official pango lineage name can only have at most three number components. A sub-lineage of a lineage with a maximal-length name (e.g., `B.1.617.2`) will get an alias. A list of aliases can be found [here](https://github.com/cov-lineages/pango-designation/blob/master/pango_designation/alias_key.json). `B.1.617.2` has the alias `AY` so that `AY.1` would be a sub-lineage of `B.1.617.2`. LAPIS is aware of aliases. Filtering `B.1.617.2*` will include every lineage that starts with `AY`. It is further possible to search for `B.1.617.2.1` which will then return the same results as `AY.1`. The use of aliases does not change the result. Internally, all aliases are expanded to represent the lineages they abbreviate.

Example of a column called `pango_lineage`:

    pango_lineage
    A.1.1
    B
    B.1.1.7
    B.1
    B.1.1.279
    B.1.1.617.2.9
    B.6.6
    AY.1

A filter for `pango_lineage=B.1.*` or equivalently `pango_lineage=B.1*` will restrict the set to the sequences with lineages:
    
    B.1.1.7
    B.1
    B.1.1.279
    B.1.1.617.2.9
    B.6.6
    AY.1


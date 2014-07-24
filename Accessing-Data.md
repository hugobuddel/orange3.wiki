# Pulling Methods for Accessing Data

Data pulling requires different ways of accessing the data than originally provided by Orange. This page describes the problem
* from the perspective of (a hypothetical/possible) ideal implementation, and
* from the perspective of the current implementation.

# From the perspective of ideal implementation

The ways to pull data should be described in generic terms as much as possible. That is, the exact nature of the dataset should not matter when designing the ways to access data; these can be filled in on a per case basis.

Nevertheless, it is useful to focus on a specific scenario. Here we consider a set of instances with specific features. There can be an arbitrary, unknown but deterministic, and/or infinite, number of instances. No specific ordering/ranking of instances should be assumed. The features can be arbitrary in number as well, but can be considered known.

Ultimately, there are only a three relevant ways to access a dataset:
* Accessing a specific item in the dataset.
* Creating a conceptual subset/selection of the dataset.
* Iterating through the dataset.

## Accessing a specific item
Accessing a specific item in the dataset will return an atomary piece of information of the dataset. E.g. this will often be a floating point number. For a set of instances a specific item is identified by
* a (unique/unambigous) identifier of the instance,
* a (unique/unambigous) identifier of the feature,
* a desired precission.

Multiple items could be accessed at the same time by specifying a multiple of the above identifiers in some fashion.

### Identifier of the Instance
A unique and unambigous identifier of each instance is necessary to access a specific data item in a set of instances. Some type of instances might not have such an identifier and can therefore not use this access method.

These identifiers should, in principle, be considered part of the instance and is therefore independent of implementation. The identifiers should not be considered sortable, because the instances themselves have no intrinsic sorting.

Nonetheless, it can be useful to refer to a specific instance based on some arbitrary ordering that is imposed upon the dataset.

### Identifier of the Feature
(Placeholder. Just a string? UCD for astro?)

### Desired Precission of the Feature.
The feature of any instance can be estimated to arbitrary levels of precission. For completeness it is therefore necessary to specify the desired precission. The identifiers of the instance and the feature define a conceptual datum and should therefore be separate from the specification of the precission.

For simplicity the precission can be assumed fixed. However, a varying level of precission can be a distinguishing factor for data pulling. For example it could allow a very quick but inprecise determination of the value of a feature to be used for quick inspection and a more complex feature determination for a relevant subset of the data.

### Possible Implementation
For tabular data in Orange, e.g. the `LazyTable` the above can be implemented in the `__getitem__()` function.
* A string can be used to identify a unique instance. In practice this string will often encode a number, since most, but not all, domains use numerical identifiers of instances. Nevertheless, these idenitifiers might not be sequential, and do not quantify anything, so there is little benefit in considering them to be numbers.
* An integer can be used to refer to a specific instance in the arbitrary way data is stored internally. This is mainly for backwards compatibility with existing parts of Orange. This number will refer to the materialized row index and thus requires either the backend to provide an easy way to predict the row number of an instance or large parts of the data to be (temporarily) materialized.
* Features(/attributes) can be specified by whatever is possible to currently specify features. Preferably by there name, but also by their index in the domain of the dataset.
* The precission can be considered fixed.

(TODO: Get the instance first, the feature second.)

(TODO: Multiple instances / features.)

## Subset Creation 
Creating a subset of the data can be considered as
* selecting all instances for which a specific condition on their features hold and
* selecting a set of features.

(Placeholder.)

### Possible Implementation
Placeholder: TBD!
* Should result in a new `LazyTable`?
* Use `__getitem__()` again as interface? How to specify the selection? Like above but give a condition/clause instead of specifying instance identifiers? How to formulate such a condition? Like an SQL where clause? Or like a Python structure a la the `Select` class in Astro-WISE?
* The desired features can probably be implemented in the same way as they are for getting features for a single instance.
* Implement using the `Filter` classes? Or use the `Filter` classes also as interface (seems ugly)?
* It seems that orange tables already support the concept of being a view onto another table. For example, see the `Table.is_view()` method. This basically checks if a Table owns it's own data.
  - (David) Could we use this instead of `LazyTable`? It seems like the view and the underlying `Table` would each maintain their own row_index, so maybe this bypasses the need to maintain a separate concept of `row_index_full`/`row_index_materialized`?
    - (Hugo) Interesting, this would indeed be useful. However, only for 'intermediate' tables in the chain. The first table should be a `LazyTable` because it (by assumption) cannot hold all the materialized data. The `Select Attributes` widget could for example then use this mechanism to send a `LazyTable` that is a view of the original one. Perhaps it already does, in that case we only have to support views in the `LazyTable` to support such widgets.
  - (David) It's not clear to me yet how we create such a table. We should check whether this view functionality is used anywhere and what options it opens up.
    - (Hugo) It is apparently a `numpy` thing: `a = numpy.arange(10); b = a[:5]; b.base is a'.

`


## Iterating over the Instances
In the sections below two methods are described to access the data: accessing the full data directly and accessing representative subsets. This can be replaced by a mechanism to iterate of the data in such a way that any set of instances is representative (to some extend).

### Possible Implementation
Iterating over the instances can be implemented with the `__iter__()` method of the `LazyTable()`. This translates very well to recursively pulling of data in the Scheme. Perhaps use yield?

Widgets that currently access `X` (and `Y`, `metas`) directly should preferably be rewritten to perform iteration if possible. Probably this will already happen with the scatterplot for to the `SqlTable` class. Perhaps widgets access the `numpy` array `X` because this is fast. However, it might be even faster to iterate and with just in time compilation (e.g. `jit` in `numba`).

The data delivery widgets should be able to provide the data in a representative way through iteration. Currently this is not possible for most of the lazy widgets.

For backwards compatibility, any data that has been instantiated should still be kept in `X` (and `Y`, `metas`).

# From the perspective of current implementation

## Access one or more specific rows 
Orange provides functionality to request rows by their row index. This works fine for tables fully materialized in memory, but is problematic for living datasets. Also filtered tables that are created from other tables pose a conceptual problem.

In essence, the problem comes down to the question what this row_index means. There are three different indexes that could be used:
* The row of the original table. This would mean that there will be 'holes' in the filtered table. Furthermore, the fundamental problem is that astronomical datasets and databases often do not contain such a row index to begin with.
* The row of the (to-be) materialized data. This is what the `Table` and `SqlTable` use. This is problematic because it might be hard to figure out what the order of the rows will be without materializing all the data, at least up to that row. It's even more difficult with slicing, which `SqlTable` hasn't solved.
* The (globally unique) identifier of the row in the original dataset. Most astronomical datasets have a unique identifier for each row. Even though these might be numerical it would be more appropriate to see them as names (that is, strings). There is currently no support for such unique row indexes.

- (David) - Does it make more sense to eliminate/bypass/override the use of row_index completely? Perhaps in line with what was discussed about supporting iteration?
  - (Hugo) - Indexing of rows is used in two ways:
    - 'Externally': Identifying and referring to a specific instance, e.g. a specific galaxy. It is useful to see whether a specific instance is in a table or request information for a specific instance. This is functionality that is not present in the current Orange, but might be useful to add.
    - 'Internally': Every instance in a table has a specific row due to the way data is stored in memory. It seems this is primarily used internally. This is present in the current Orange, but does not really add useful information. However, it cannot be removed at the moment because it breaks things.

    Perhaps the best way forward is to add support for iteration and globally unique identifiers and subsequently try to reduce the need for row indexes, while trying to maintain backwards compatibility.

- (David) - Or from a different point of view, does it matter if the row indices change/break? How are they used? It would disrupt sorting, but perhaps functionality like this should be disabled when working with LazyTable? Actually I'm not in favour of this, just throwing it out there as an option.
  - (Hugo) - Sorting is kinda impossible with a living dataset. It's like making an [alphabetical list of all humans](http://hitchhikers.wikia.com/wiki/Bowerick_Wowbagger): ~10 people are born or deceased by the time you're done. (And determining the time of birth/death cannot be done with sub-second accuracy, therefore you cannot ever make a perfect list.) Perhaps anything that requires sorting can be achieved in another way? Sorting is never a goal on it's own.


### Way forward
(Placeholder. Use materialized row index for internal stuff within a widget, like looping over all materialized data? Use globally unique identifier for inter-widget and inter-application communication?)

### More about astronomical indexes
(Placeholder. Discuss that even though the rows could conceivably be sorted, it is still not feasible to number the rows because materializing rows early in the table might require extensive processing of raw data etc.)

## Access all the rows
Accessing all the data at once is the second mechanism provided by Orange. Accessing all the data also works well with materialized datasets, but not with living data. There are several ways forward:
* Fake full data access and just give widgets the data that is currently materialized when they try to access all the data. This requires always some data to be available and would benefit from informing the widget when there is more data available. This is currently implemented.
* Improve widgets to use one of the not-implemented data access methods below so they never try to access all the data. Of course, unless they absolutely need to, but those scenario's can often be solved with even better access methods.

## Access a conceptual subset of the data
Most widgets only need a specific subset of the data. For example, for a scatter plot it is only necessary to access the data that will be on the plot. Often this boils down to a specific selection criterion on the attributes and rows that could, for example, be translated in the `WHERE` clause of an SQL-query. There are two ways to achieve this:
* Let the widgets access a specific part of the original table.
* Let the widgets create a new table that represents only the desired subset.

A combination/unification of these two might be the best option. The widgets access a specific subset of the a `LazyTable`. As a result, the `LazyTable` creates a new `LazyTable` that represents only that subset and returns it to the widget. The `Filter` classes can be for the creation of these filtered tables, see e.g [Issue #9](https://github.com/hugobuddel/orange3/issues/9).

(David) - Also consider the continuity of the data. E.g. If a scatter plot receives a certain subset of data, and then the user zooms in so that a new subset is requested, the new subset should include relevant points from the old subset (so that points on the scatterplot don't disappear/move when zooming in).

(Hugo) - Continuity of data can be achieved is by storing any instantiated data not in the filtered table, but by (primarily) in the original table. This might be automatic if the filtered table is a view of the original one, as you suggest above. This is similar to what I tried to describe in the DecouplingStorage document on Dropbox for Astro-WISE.

### How to specify RoI
(Placeholder. How to specify Region of Interest? Current dictionary implementation is annoying. Ultimately translate everything to `Filter` classes and use those?)

### Combine with representative subsets
(Placeholder. Combine with access method below.)

## Access a lower precision subset of the data
Most widgets can do their analysis or visualization with only a small percentage of the data. Therefore it should be possible to access the data in parts.

(TODO: this is conceptually perpendicular to the access method described above. Here we desire in essence all the data, but are happy with a subset that conceptually means the same, but is just smaller. Above we desire a subset of the data that has a different meaning, for example selecting only stars.)

### Representative subset of rows
The simplest ways to achieve such a subset for tabular data is to access a representative subset of rows. There are two ways to request such a subset of rows:
* Access a specific percentage. This might not work well for living datasets that could have an undetermined (but deterministic) number of rows.
* Access a specific number of rows.

What is necessary to implement such a mechanism is
* an interface between the widgets and the table to access such a subset and
* an implementation of the data-delivery widget that can give representative subsets of data.

### Extension beyond tables
(Placeholder: The 'lower precision subset of the data' concept can be extended beyond tables. E.g. images could be accessed in varying resolutions. Numerical values (e.g. within tables) could be accessed in varying precision.)


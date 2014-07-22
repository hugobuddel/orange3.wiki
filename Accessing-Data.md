# Pulling Methods for Accessing Data

Data pulling requires different ways of accessing the data than originally provided by Orange.

## Access one or more specific rows 
Orange provides functionality to request rows by their row index. This works fine for tables fully materialized in memory, but is problematic for living datasets. Also filtered tables that are created from other tables pose a conceptual problem.

In essence, the problem comes down to the question what this row_index means. There are three different indexes that could be used:
* The row of the original table. This would mean that there will be 'holes' in the filtered table. Furthermore, the fundamental problem is that astronomical datasets and databases often do not contain such a row index to begin with.
* The row of the (to-be) materialized data. This is what the `Table` and `SqlTable` use. This is problematic because it might be hard to figure out what the order of the rows will be without materializing all the data, at least up to that row. It's even more difficult with slicing, which `SqlTable` hasn't solved.
* The (globally unique) identifier of the row in the original dataset. Most astronomical datasets have a unique identifier for each row. Even though these might be numerical it would be more appropriate to see them as names (that is, strings). There is currently no support for such unique row indexes.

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




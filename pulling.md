# Data Pulling in Orange.

Data Pulling is used to achieve two intertwined goals:
* Scalability from a few rows to billions of rows.
* Relieving the user of manual data management.

A core concept of data pulling is making the data a living entity itself that takes care of data management and scaleability. E.g. the data knows how to create/retrieve/convert itself. This allows the user of Orange to perform exactly the same actions as before irrespective of the size of the data.

A new 'living' data class for tabular data has been designed to represent this living dataset, the `LazyTable`. Most widgets can work with this new data class directly because it inherits from `Table`. New widgets have been designed that can send `LazyTable`s as output and some analysis/visualization widgets have been adapted where necessary.

## Scenario

A typical visualization scenario with data pulling goes as follows.

1. The user creates a Scheme with at least one lazy input widget, e.g. the `LazyFile`, which is functionally (almost) equivalent to the normal `File` widget.
2. The user specifies a dataset he/she wants to visualize. This dataset can be of arbitrary or even unknown size.
3. The lazy widgets creates a `LazyTable` instance that represents this full dataset, but does not 'contain' any materialized data.
4. The visualisation/analysis widgets request the minimum amount of data they need to create the visualization/do the analysis. There are several ways to perform these requests, which are described below.
5. The `LazyTable` requests the required data from the lazy widget, unless the data is cached in memory.
6. The lazy widget creates/retrieves the requested data and delivers it to the `LazyTable`, which relays the data to the visualization widget. There are several ways to achieve this as well, which are described below.

## Data Pulling Classes
There are two kinds of classes related to data pulling: data (lines in the Scheme) and widgets (nodes in the Scheme). These have different responsibilities.

### Widgets
All widgets are equal, but some are more equal than others. Three different types of lazy widgets can be distinguished:
* Visualization or Analysis widgets that do not need an outgoing Orange-link. These widgets should be designed that they access/request/pull the minimum amount of data necessary for the job at hand. Precision should be sacrificed for scaleability if necessary. E.g. a scatterplot widget only needs data for the parameters and value-ranges that are shown in the plot. Furthermore, a plot of a representative subset of 1000 instances is usually preferable to a plot of a billion instances.
* Data delivery widgets that do not have an incoming Orange-link. Placeholder.
* Intermediate widgets that have both incoming and outgoing Orange-links. Placeholder.

Note that in a full lazy scheme, data delivery widgets can still have incoming links. E.g. the `SAMPWidget` retrieves its data over the internet. However these links are not shown in the Orange Scheme.

### Data
Placeholder

## Data requests
Placeholder

## Data deliveries
Placeholder

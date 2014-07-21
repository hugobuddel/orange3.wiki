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

## Classes
Placeholder

## Data requests
Placeholder

## Data deliveries
Placeholder

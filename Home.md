## Contents

* [Context](https://github.com/ARS-toscana/Cube/wiki#context)
* [Purpose](https://github.com/ARS-toscana/Cube/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/Cube/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/Cube/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/Cube/wiki#arguments-of-the-function)
* [Examples](https://github.com/ARS-toscana/Cube/wiki#examples)



## Context

The term ‘cube’ refers to the notion of  [OLAP cube](https://en.wikipedia.org/wiki/OLAP_cube). ‘OLAP’ is the acronym of On-Line Analytical Processing. In this context, a _dimension_ is a set of variables in hierarchical order. The set of variables in a dimension are called its <i>levels</i>. For instance, a geographical dimension can contain 3 levels: city, country, continent; the dimension of “age” may contain 4 levels: age, age bands of 5 years, age bands of  10 years, all ages; the gender dimension contains two levels: genders separated, and all genders. In this example, the minimum level of each dimension is captured by a corresponding variable, and each of the dimensions has associated as many variables as their levels.

This function is designed to aggregate numeric data, called _measures_, over all combinations of levels of dimensions. The aggregation is performed using summary statistics.

## Purpose

Cube takes as input a dataset with measures labelled with a combination of the minimum levels of a set of predefined dimensions. Dimensions may be numeric or character variables. The function applies summary statistics (sum, mean, ...) to specified numeric columns. Summary statistics are computed over all the permutations of all levels of the dimensions, thus generating partial statistics.

The output dataset also contains indicators of the levels of aggregation of each dimension.

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Structure of input data

The input dataset contains two types of columns
* minimum level of each dimension
* measures (numerical variables) to which the statistics are to be applied

The hierarchy of each dimension may be specified in the data as well, otherwise it may be specified in a separate dataset, or in a list of list. In this example, we have one measure, N, and three dimensions: Geography, Calendar Time, and Gender.

| N   | Location  | Country | Continent | Year |  Gender |
|-----|-----------|------|------|------|--------|
| 15  | New York  | US | North America | 2020 | F      |
| 31  | New York  | US | North America | 2020 | M      |
| 73  | New York  | US | North America | 2021 | F      |
| 42  | New York  | US | North America | 2021 | M      |
| 21  | Toronto   | Canada | North America | 2020 | F      |
| 12  | Toronto   | Canada | North America | 2020 | M      |
| 23  | Toronto   | Canada | North America | 2021 | F      |
| 98  | Toronto   | Canada | North America | 2021 | M      |
| 35  | Paris     | France | Europe | 2020 | F      |
| 43  | Paris     | France | Europe | 2020 | M      |
| 21  | Paris     | France | Europe | 2021 | F      |
| 87  | Paris     | France | Europe | 2021 | M      |


We must specify the hierarchy for the three dimensions.

<i>Geography</i>

The first dimension is Geography, it is a categorical variable, and has three levels. The minimum level is stored in the dataset in the variable Location. The second level is stored in the dataset in the variable Country and has three values: Canada, US and France. 
The third level is stored in the variable Continent and has two values: North America and Europe

<i>Calendar Time</i>

The second dimension is Calendar Time, and has two levels.  The minimum level is stored in the dataset in the variable Year, whic is a numeric variable. The second level is to be called 'FiveYearPeriod', and includes one value: 2020-2024. This dimension is not stored in the dataset, but must be assigned with a rule that establishes the intervals to categorise the numerical variable Year.

<i>Gender</i>

The Third dimension is Gender and has two levels.  The minimum level is stored in the dataset in a variable with the same name as the dimension, Gender. The second level is called 'AllGenders' and includes one value: All. This can be assigned by specifying that the second and highest levels includes all the values of the minimum level.

## Contents

* [Context](https://github.com/ARS-toscana/Cube/wiki#context)
* [Purpose](https://github.com/ARS-toscana/Cube/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/Cube/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/Cube/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/Cube/wiki#arguments-of-the-function)
* [Examples](https://github.com/ARS-toscana/Cube/wiki#examples)



## Context

The term ‘cube’ refers to the notion of  [OLAP cube](https://en.wikipedia.org/wiki/OLAP_cube). ‘OLAP’ is the acronym of On-Line Analytical Processing. In this context, a _dimension_ is a set of variables in hierarchical order. The set of variables in a dimension are called its <i>levels</i>. For instance, a geographical dimension can contain 3 levels: city, country, continent; the dimension of “age” may contain 4 levels: age, age bands of 5 years, age bands of  10 years, all ages; the gender dimension contains two levels: genders separated, and all genders. In this example, the minimum level of each dimension is captured by a corresponding variable, and each of the dimensions has associated as many variables as their levels.

This function is designed to aggregate numeric data, called _measures_, over all combinations of levels of dimensions. The aggregation is performed using summary statistics.

## Purpose

Cube takes as input a dataset with measures labelled with a combination of the minimum levels of a set of predefined dimensions. Dimensions may be numeric or character variables. The function applies summary statistics (sum, mean, ...) to specified numeric columns. Summary statistics are computed over all the permutations of all levels of the dimensions, thus generating partial statistics.

The output dataset also contains indicators of the levels of aggregation of each dimension.

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Structure of input data

The input dataset contains two types of columns
* minimum level of each dimension
* measures (numerical variables) to which the statistics are to be applied

The hierarchy of each dimension may be specified in the data as well, otherwise it may be specified in a separate dataset, or in a list of list. In this example, we have one measure, N, and three dimensions: Geography, Calendar Time, and Gender.

| N   | Location  | Country | Continent | Year |  Gender |
|-----|-----------|------|------|------|--------|
| 15  | New York  | US | North America | 2020 | F      |
| 31  | New York  | US | North America | 2020 | M      |
| 73  | New York  | US | North America | 2021 | F      |
| 42  | New York  | US | North America | 2021 | M      |
| 21  | Toronto   | Canada | North America | 2020 | F      |
| 12  | Toronto   | Canada | North America | 2020 | M      |
| 23  | Toronto   | Canada | North America | 2021 | F      |
| 98  | Toronto   | Canada | North America | 2021 | M      |
| 35  | Paris     | France | Europe | 2020 | F      |
| 43  | Paris     | France | Europe | 2020 | M      |
| 21  | Paris     | France | Europe | 2021 | F      |
| 87  | Paris     | France | Europe | 2021 | M      |


We must specify the hierarchy for the three dimensions.

<i>Geography</i>

The first dimension is Geography, it is a categorical variable, and has three levels. The minimum level is stored in the dataset in the variable Location. The second level is stored in the dataset in the variable Country and has three values: Canada, US and France. 
The third level is stored in the variable Continent and has two values: North America and Europe

<i>Calendar Time</i>

The second dimension is Calendar Time, and has two levels.  The minimum level is stored in the dataset in the variable Year, whic is a numeric variable. The second level is to be called 'FiveYearPeriod', and includes one value: 2020-2024. This dimension is not stored in the dataset, but must be assigned with a rule that establishes the intervals to categorise the numerical variable Year.

<i>Gender</i>

The Third dimension is Gender and has two levels.  The minimum level is stored in the dataset in a variable with the same name as the dimension, Gender. The second level is called 'AllGenders' and includes one value: All. This can be assigned by specifying that the second and highest levels includes all the values of the minimum level.

## Structure of output data

Let's consider the case when in the example above, we apply 'sum' to the measure N. The output will be the following

| N   | Geography-label | CalendarTime-label | Gender-label | Geography-level_order | CalendarTime-level_order | Gender-level_order |
|-----|-----------------|--------------------|--------------|-----------------|--------------------|--------------|
| 15  | New York        | 2020               | F            | 1               | 1                  | 1            |
| 31  | New York        | 2020               | M            | 1               | 1                  | 1            |
| ... | ...             | ...                | ...          | 1               | 1                  | 1            |
| 15  | US              | 2020               | F            | 2               | 1                  | 1            |
| ... | ...             | ...                | ...          | 2               | 1                  | 1            |
| 36  | North America   | 2020               | F            | 99              | 1                  | 1            |
| ... | ...             | ...                | ...          | 99              | 1                  | 1            |
| 88  | New York        | 2020-2024          | F            | 1               | 99                 | 1            |
| ... | ...             | ...                | ...          | 1               | 99                  | 1            |
| 46  | New York        | 2020               | AllGender    | 1               | 1                  | 99           |
| ... | ...             | ...                | ...          | 1               | 1                  | 99           |
| 88  | US              | 2020-2024          | F            | 2               | 99                 | 1            |
| ... | ...             | ...                | ...          | 2               | 99                 | 1            |
| 188 | North America   | 2020-2024          | F            | 99              | 99                 | 1            |
| ... | ...             | ...                | ...          | 99              | 99                 | 1            |
| 315 | North America   | 2020-2024          | AllGender    | 99              | 99                 | 99           |
| 186 | Europe          | 2020-2024          | AllGender    | 99              | 99                 | 99           |

More in general, the output will contain
* aggregated measure(s); note that each input measure can be aggregated in one or more different ways (e.g, both mean and standard deviation)
* label of each dimension, named <i>dimension</i>-label: this variable contains values that can be displayed in a table
* order of the level within the hierarchy of each dimension, named <i>dimension</i>-level_order: this variable contains the the order that the level of aggregation has in the hierarchy of the dimension

and, as an option
* order of the values of a label within each level of its dimension (numeric or string variable), named <i>dimension</i>_label_order
* names of the levels of each dimension, named <i>dimension</i>_level_name
* labels of the levels of each dimension, named <i>dimension</i>_level_label 

If only one statitics is computed, the output measures have the same name of the input measures. Otherwise, it has the name of the statistics followed by the name of the measure, e.g., the mean of teh variable age is called <i>mean_age</i>.

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Notes

Note that in the input dataset, the minimum levels of each dimension may not be a primary key: if so, they are aggregated first.

In the output, the set of variables <i>dimension</i>-label are a primary key <i>within strata of the variables</i> <i>dimension</i>-level_order. Indeed, the same value may appear in different levels of a dimension. One example is when a province has the same name as its main city (e.g., the province of Utrecht in the Netherlands has the same name as its main city, Utrecht).

When a dimension has its levels stored in the dataset, the function will check that the levels do form indeed a dimension, that is, that each value of one dimension is uniquely assigned to one value in the next dimension. If this is not the case, the function will throw an error <i>"The assigned dimension XXXX is not a dimension, because values YYYY of the level ZZZZ are not uniquely assigned to one value in the next level WWWW".</i>

The user may want to specify how the values of a specific  level should be ordered in the output, and possibly have the function generate a corresponding numeric or string variable incorporating such ordering. This will be assigned ...
...

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Arguments of the function


```
output <- Cube(input = ..., 
				dimensions = ...,
				levels = ...,
				measures = ...,
				[statistics = ...,
				computetotal = ...,
                                rule_from_numeric_to_categorical = ...,
                                order = ...,
                                label = ...
                                ]
                    ) 
```
<i>input</i>

The input data table

<i>dimensions</i>

It's a vector of strings, listing the names of the dimensions. For example

```
dimensions = c("Geography","CalendarTime","Gender")
```

<i>levels</i>

It's a 2-levels list. The arguments are the names of the dimensions, the content the ordered list of levels. For example 

```
assigned_levels <- vector(mode="list")
assigned_levels[["Geography"]] <- c("Location","Country","Continent")
assigned_levels[["CalendarTime"]] <- c("Year","FiveYears")
assigned_levels[["Gender"]] <- c("Gender")

```

<i>measures</i>

It's a vector of strings, listing the names of the measures. For example

```
measures = c("N")
```

<i>statistics (optional)</i>

It's a list, listing the statistics to be applied to each measure. For example

```
statistics = list(
				list(c("sum") ,c("N")),
				list(c("mean","sd"),c("age"))
				)
```

If this argument is not specified, the function computes sums of all the measures.

<i>computetotal (optional)</i>


It's a vector of strings, listing the dimensions whose levels have a final level (not specified in the <i>level</i> argument above) containing alla values. For example

```
computetotal = c("Gender")
```
                             
<i>rule_from_numeric_to_categorical (optional)</i>

If a level is numeric, and the next level is computed on top of it based on some rule, the rule is stored in this 3-level list. The syntax is as follows

```
assigned_rule <- vector(mode="list")
assigned_rule[["CalendarTime"]][["FiveYears"]] <- list("split_in_bands","Year",c(2020,2025,2030))

rule_from_numeric_to_categorical = assigned_rule

```
The first argument of the list is the dimension, the second the level to be computed. The content is a list whose first element specifies the rule, the second the level to whom the rule is applied, and the third some additional parameter. The available rules are the following

| first element   | second element | third element | action        |
|-----------------|-------------------|---------------|---------------|
| split_in_bands  | level to be split | extremes of the intervals| splits the levelinto intervals, closed on the left, open on the right |
| ...  | ... | ... | ... |

                                
<i>order</i>

It's a 3-levels list specifying the names of the variable containing the ordering of the values of a level of a dimension. For example 

```
assigned_order <- vector(mode="list")
assigned_order[["Geography"]][["Location"]] <- "orderOfCities"

order = assigned_order

```


<i>label</i> 

...
                                

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Examples

### Example 1
To obtain the output described above from the input of the example, the following assignements need to be made

```
# assign the levels of each dimension
assigned_levels <- vector(mode="list")
assigned_levels[["Geography"]] <- c("Location","Country","Continent")
assigned_levels[["CalendarTime"]] <- c("Year","FiveYears")
assigned_levels[["Gender"]] <- c("Gender")

# assign the intervals needed to create FiveYears

assigned_rule <- vector(mode="list")
assigned_rule[["CalendarTime"]][["FiveYears"]] <- list("split_in_bands","Year",c(2020,2025,2030))
```

Then the syntax of the function is as follows.
```

output <- Cube(input = data_example,
               dimensions = c("Geography","CalendarTime","Gender"),
               levels = assigned_levels,
               measures = c("N"),
               computetotal = c("Gender"),
               rule_from_numeric_to_categorical = assigned_rule
               )

```
This example is stored [here](https://github.com/ARS-toscana/Cube/tree/main/example_01)


## Structure of output data

Let's consider the case when in the example above, we apply 'sum' to the measure N. The output will be the following

| N   | Geography-label | CalendarTime-label | Gender-label | Geography-level_order | CalendarTime-level_order | Gender-level_order |
|-----|-----------------|--------------------|--------------|-----------------|--------------------|--------------|
| 15  | New York        | 2020               | F            | 1               | 1                  | 1            |
| 31  | New York        | 2020               | M            | 1               | 1                  | 1            |
| ... | ...             | ...                | ...          | 1               | 1                  | 1            |
| 15  | US              | 2020               | F            | 2               | 1                  | 1            |
| ... | ...             | ...                | ...          | 2               | 1                  | 1            |
| 36  | North America   | 2020               | F            | 99              | 1                  | 1            |
| ... | ...             | ...                | ...          | 99              | 1                  | 1            |
| 88  | New York        | 2020-2024          | F            | 1               | 99                 | 1            |
| ... | ...             | ...                | ...          | 1               | 99                  | 1            |
| 46  | New York        | 2020               | AllGender    | 1               | 1                  | 99           |
| ... | ...             | ...                | ...          | 1               | 1                  | 99           |
| 88  | US              | 2020-2024          | F            | 2               | 99                 | 1            |
| ... | ...             | ...                | ...          | 2               | 99                 | 1            |
| 188 | North America   | 2020-2024          | F            | 99              | 99                 | 1            |
| ... | ...             | ...                | ...          | 99              | 99                 | 1            |
| 315 | North America   | 2020-2024          | AllGender    | 99              | 99                 | 99           |
| 186 | Europe          | 2020-2024          | AllGender    | 99              | 99                 | 99           |

More in general, the output will contain
* aggregated measure(s); note that each input measure can be aggregated in one or more different ways (e.g, both mean and standard deviation)
* label of each dimension, named <i>dimension</i>-label: this variable contains values that can be displayed in a table
* order of the level within the hierarchy of each dimension, named <i>dimension</i>-level_order: this variable contains the the order that the level of aggregation has in the hierarchy of the dimension

and, as an option
* order of the values of a label within each level of its dimension (numeric or string variable), named <i>dimension</i>_label_order
* names of the levels of each dimension, named <i>dimension</i>_level_name
* labels of the levels of each dimension, named <i>dimension</i>_level_label 

If only one statitics is computed, the output measures have the same name of the input measures. Otherwise, it has the name of the statistics followed by the name of the measure, e.g., the mean of teh variable age is called <i>mean_age</i>.

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Notes

Note that in the input dataset, the minimum levels of each dimension may not be a primary key: if so, they are aggregated first.

In the output, the set of variables <i>dimension</i>-label are a primary key <i>within strata of the variables</i> <i>dimension</i>-level_order. Indeed, the same value may appear in different levels of a dimension. One example is when a province has the same name as its main city (e.g., the province of Utrecht in the Netherlands has the same name as its main city, Utrecht).

When a dimension has its levels stored in the dataset, the function will check that the levels do form indeed a dimension, that is, that each value of one dimension is uniquely assigned to one value in the next dimension. If this is not the case, the function will throw an error <i>"The assigned dimension XXXX is not a dimension, because values YYYY of the level ZZZZ are not uniquely assigned to one value in the next level WWWW".</i>

The user may want to specify how the values of a specific  level should be ordered in the output, and possibly have the function generate a corresponding numeric or string variable incorporating such ordering. This will be assigned ...
...

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Arguments of the function


```
output <- Cube(input = ..., 
				dimensions = ...,
				levels = ...,
				measures = ...,
				[statistics = ...,
				computetotal = ...,
                                rule_from_numeric_to_categorical = ...,
                                order = ...,
                                label = ...
                                ]
                    ) 
```
<i>input</i>

The input data table

<i>dimensions</i>

It's a vector of strings, listing the names of the dimensions. For example

```
dimensions = c("Geography","CalendarTime","Gender")
```

<i>levels</i>

It's a 2-levels list. The arguments are the names of the dimensions, the content the ordered list of levels. For example 

```
assigned_levels <- vector(mode="list")
assigned_levels[["Geography"]] <- c("Location","Country","Continent")
assigned_levels[["CalendarTime"]] <- c("Year","FiveYears")
assigned_levels[["Gender"]] <- c("Gender")

```

<i>measures</i>

It's a vector of strings, listing the names of the measures. For example

```
measures = c("N")
```

<i>statistics (optional)</i>

It's a list, listing the statistics to be applied to each measure. For example

```
statistics = list(
				list(c("sum") ,c("N")),
				list(c("mean","sd"),c("age"))
				)
```

If this argument is not specified, the function computes sums of all the measures.

<i>computetotal (optional)</i>


It's a vector of strings, listing the dimensions whose levels have a final level (not specified in the <i>level</i> argument above) containing alla values. For example

```
computetotal = c("Gender")
```
                             
<i>rule_from_numeric_to_categorical (optional)</i>

If a level is numeric, and the next level is computed on top of it based on some rule, the rule is stored in this 3-level list. The syntax is as follows

```
assigned_rule <- vector(mode="list")
assigned_rule[["CalendarTime"]][["FiveYears"]] <- list("split_in_bands","Year",c(2020,2025,2030))

rule_from_numeric_to_categorical = assigned_rule

```
The first argument of the list is the dimension, the second the level to be computed. The content is a list whose first element specifies the rule, the second the level to whom the rule is applied, and the third some additional parameter. The available rules are the following

| first element   | second element | third element | action        |
|-----------------|-------------------|---------------|---------------|
| split_in_bands  | level to be split | extremes of the intervals| splits the levelinto intervals, open on the left |
| ...  | ... | ... | ... |

                                
<i>order</i>

It's a 3-levels list specifying the names of the variable containing the ordering of the values of a level of a dimension. For example 

```
assigned_order <- vector(mode="list")
assigned_order[["Geography"]][["Location"]] <- "orderOfCities"

order = assigned_order

```


<i>label</i> 

...
                                

...

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Examples

### Example 1
To obtain the output described above from the input of the example, the following assignements need to be made

```
# assign the levels of each dimension
assigned_levels <- vector(mode="list")
assigned_levels[["Geography"]] <- c("Location","Country","Continent")
assigned_levels[["CalendarTime"]] <- c("Year","FiveYears")
assigned_levels[["Gender"]] <- c("Gender")

# assign the intervals needed to create FiveYears

assigned_rule <- vector(mode="list")
assigned_rule[["CalendarTime"]][["FiveYears"]] <- list("split_in_bands","Year",c(2020,2025,2030))
```

Then the syntax of the function is as follows.
```

output <- Cube(input = data_example,
               dimensions = c("Geography","CalendarTime","Gender"),
               levels = assigned_levels,
               measures = c("N"),
               computetotal = c("Gender"),
               rule_from_numeric_to_categorical = assigned_rule
               )

```
This example is stored [here](https://github.com/ARS-toscana/Cube/tree/main/example_01)

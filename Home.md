## Contents

* [Context](https://github.com/ARS-toscana/Cube/wiki#context)
* [Purpose](https://github.com/ARS-toscana/Cube/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/Cube/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/Cube/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/Cube/wiki#arguments-of-the-function)
* [Examples](https://github.com/ARS-toscana/Cube/wiki#examples)

## Context

The term ‘cube’ refers to the notion of  [OLAP cube](https://en.wikipedia.org/wiki/OLAP_cube). ‘OLAP’ is the acronym of On-Line Analytical Processing. Consider a dataset including multiple variables. In this dataset, a _dimension_ is a set of variables in hierarchical order. The variables in a dimension are called its <i>levels</i>. For a set of variables to be a dimension, each value of a lower level must be uniquely assigned to one value in the upper level. The minumum level is therefore the most granular, and the maximum is the most aggregated. For instance, a geographical dimension can contain 3 levels: city, country, continent; the dimension of “age” may contain 4 levels: age, age bands of 5 years, age bands of  10 years, all ages; the gender dimension contains two levels: genders separated, and all genders. In this example, the minimum level of each dimension is captured by a corresponding variable, and each of the dimensions has associated as many variables as their levels.

This function is designed to aggregate numeric data, called _measures_, over all combinations of levels of dimensions. The aggregation is performed using summary statistics. 

## Purpose

Cube takes as input a dataset with measures labelled with a combination of the minimum levels of a set of predefined dimensions. The levels of a dimension may be numeric or character variables. The function applies summary statistics (sum, mean, ...) to specified numeric columns. Summary statistics are computed over all the permutations of all levels of the dimensions, thus generating partial statistics.

The output dataset also contains indicators of the levels of aggregation of each dimension.

The function can also be used to produce an archive of descriptive statistics of an individual-level dataset (so called 'Table 1').

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Structure of input data

The input dataset contains at least two types of columns
* minimum level of each dimension (that is, the variable which is the most granular in each dimension)
* measures (numerical variables) to which the statistics are to be applied

The hierarchy of each dimension may be included in the input dataset as well, otherwise it may be specified in a separate dataset, or in a 2-levels R list. The choice depends on what is more practical for the user, and we will see some examples.

In this example, we have one measure, N, and three dimensions: Geography, Calendar Time, and Gender.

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

The first dimension is Geography, it has three levels, all categorical. The minimum level is stored in the dataset in the variable Location. The second level is stored in the dataset in the variable Country and has three values: Canada, US and France. 
The third level is stored in the variable Continent and has two values: North America and Europe

<i>Calendar Time</i>

The second dimension is Calendar Time, and has two levels.  The minimum level is stored in the dataset in the variable Year, whic is a numeric variable. The second level is to be called 'FiveYearPeriod', and includes one value: 2020-2024. This level is not stored in the dataset, but must be assigned with a rule that establishes the intervals to categorise the numerical variable Year.

<i>Gender</i>

The Third dimension is Gender and has two levels.  The minimum level is stored in the dataset in a variable with the same name as the dimension, Gender. The second level is called 'AllGenders' and includes one value: All. This can be assigned by specifying that the second and highest levels includes all the values of the minimum level.

## Structure of output data

Let's consider the case when in the example above, we apply 'sum' to the measure N. The output will be the following

| N   | Geography_LabelValue | CalendarTime_LabelValue | Gender_LabelValue | Geography_LevelOrder | CalendarTime_LevelOrder | Gender_LevelOrder |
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
* aggregated measure(s); note that each input measure can be aggregated in one or more different ways (e.g, both mean and standard deviation). If only one statitics is computed, the output measures have the same name of the input measures. Otherwise, it has the name of the statistics followed by the name of the measure, e.g., the mean of the variable age is called <i>mean_age</i>
* label of each dimension, named <i>dimension</i>_LabelValue: this variable contains values that can be displayed in a table
* order of the level within the hierarchy of each dimension, named <i>dimension</i>_LevelOrder: this variable contains the the order that the level of aggregation has in the hierarchy of the dimension. The variable is integer and the maximum order is indicated with 99.

As an option, the output may also contain
* auxiliary variables, useful to format tables of results:  
   * order of the values of <i>dimension</i>_LabelOrder, within each level of its dimension: this is numeric variable named <i>dimension</i>-value_order
   * names of the levels of each dimension, named <i>dimension</i>_LevelName
   * labels of the levels of each dimension, named <i>dimension</i>_LevelLabel 
* proportions: as an option, counts of the lower level(s) of a dimensions are computed as a proportion within specified higher level(s): the variable prop_<i>dimension</i> _ <i>varcount</i> _ <i>LevelOrder</i> contains the sum of <i>varcount</i> calculated as a proportion of the level <i>LevelOrder</i> in the dimension <i>dimension</i>, see Example 2 below.

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

## Notes

Note that in the input dataset, the minimum levels of each dimension may not be a primary key: if so, they are aggregated first.

In the output, the set of variables <i>dimension</i>-label are a primary key <i>within strata of the variables</i> <i>dimension</i>-level_order. Indeed, the same value may appear in different levels of a dimension. One example is when a province has the same name as its main city (e.g., the province of Utrecht in the Netherlands has the same name as its main city, Utrecht).

When a dimension has its levels stored in the dataset, the function will check that the levels do form indeed a dimension, that is, that each value of one level is uniquely assigned to one value in the next level. If this is not the case, the function will throw an error <i>"The assigned dimension XXXX is not a dimension, because values YYYY of the level ZZZZ are not uniquely assigned to one value in the next level WWWW".</i>

The user may want to specify how the values of a specific  level should be ordered in the output. The variables containing such order must be included in the input data and are assigned in the argument _order_.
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
                                label = ...,
                                proportion = proportion_rule,
                                savhierarchy = F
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
				list(c("proportion"),c("N")),
				list(c("mean","sd"),c("age"))
				)
```

If this argument is not specified, the function computes sums of all the measures.

The statistics 'proportion' is used to calculate the frequency of the values of the levels of the dimensions, considered as a categorical variable. The frequency of the values of each level are computed as a proportion over the next level.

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
In case a level is not specified, the order of its values is assumed to be lexicographic, or specified via a vector, see option <i>order_vector</i>. If both options are specified for a same level, an error is thrown.

<i>order_vector</i>

It's a 3-levels list specifying  the ordering of the values of a level of a dimension in the form of a vector 

```
assigned_order_vector <- vector(mode="list")
assigned_order_vector[["Geography"]][["Location"]] <- c("New York","Toronto","Paris")

order_vector = assigned_order_vector

```
<i>proprotion</i>

It's a 3-levels list specifying the level(s) of the hierarchy that must be usd as denominator(s) of the variables proportion. An example of assignement is as follows, where we want proportion to be computed using as a denominator the maximum aggregation level (99)

```
proportion_rule <- vector(mode="list")
proportion_rule[["Geography"]][["N"]] <- 99
proportion_rule[["Gender"]][["N"]] <- 99
```
<i>summary_threshold (optional)</i>

Integer. Create a secondary data.frame called "summary_threshold" and saved in the global environment. All the measures defined in the parameter "measures" will be censored using the number defined here. g.e. if summary_threshold = 5 all records with measures <5 and >0 will be recoded as "<5". 0 will be left as 0
```
summary_threshold  = 5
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
# apply the function: note that the dimension Gender has its total computed, and that the statistics are not assigned, thus making Cube compute the default statistics (sum)

output <- Cube(input = data_example,
               dimensions = c("Geography","CalendarTime","Gender"),
               levels = assigned_levels,
               measures = c("N"),
               computetotal = c("Gender"),
               rule_from_numeric_to_categorical = assigned_rule,
               summary_threshold = 100,
               order = assigned_order
               )
```
This example is stored [here](https://github.com/ARS-toscana/Cube/tree/main/example_01)

### Example 2

In this example we use the function Cube to generate an archive of descriptive statistics of an individual-level dataset, represented here.

person_id | gender | age | ageband | ageband_num | followup | exposure|
---------|--------|-----|---------|----------|----------|------------|
P001 | F | 0 | 0-4 | 0 | 106 | 0 |
... | ... | ... | ... | 0 | ... | ... |
P003 | F | 0 | 0-4 | 0 | 62 | 0 |
... | ... | ... | ... | 0 | ... | ... |
P006 | F | 11 | 5-17 | 5 | 109 | 0 |
... | ... | ... | ... | 0 | ... | ... |
P008 | F | 19 | 18-44 | 18 | 94 | 0 |
... | ... | ... | ... | 0 | ... | ... |
P018 | F | 48 | 45-64 | 45 | 57 | 0
... | ... | ... | ... | 0 | ... | ... |
P029 | F | 70 | 65+ | 65 | 122 | 0
... | ... | ... | ... | 0 | ... | ... |
P036 | M | 0 | 0-4 | 0 | 66 | 0
... | ... | ... | ... | 0 | ... | ... |
P069 | F | 0 | 0-4 | 0 | 130 | 1
... | ... | ... | ... | 0 | ... | ... |

_gender_ is a categorical variable with 2 values (M, F), _age_ is continuous, _ageband_ is categorical and has values 0-4, 5-17, 18-44, 45-64, 65+; the order of the values of ageband is stored in the numeric variable _ageband_num_; _followup_ is a continuous variable storing the number of days the individual is in the study; and _exposure_ is a binary variable. We want to use Cube to store the descriptive statistics of this dataset, both across exposure strata, and in the total population.

The exposure variable is a stratum and must be assigned as a dimension Exposure, with two levels: the first is _exposure_, and the second is obtained by including Exposure in the argument _computetotal_.

To set counts of individuals we generate an auxiliary variable N := 1, and to compute counts of individuals, mean and standard deviation of age, and median of followup time, we assign statistics as follows

```
assigned_statistics <- vector(mode="list")
assigned_statistics[["N"]] <- c("sum")
assigned_statistics[["age"]] <- c("mean","sd")
assigned_statistics[["followup"]] <- "median"
```

To compute distribution of the catagorical variables _ageband_ and _gender_, we consider themselves as dimensions, in this case with two levels. We want to describe the proportion of males and the proportion of females in the higher lavel, and the proportion of each ageband in its corresponding higher level, and here is the syntax to do so.

```
proportion_rule <- vector(mode="list")
proportion_rule[["Ageband"]][["N"]] <- 99
proportion_rule[["Gender"]][["N"]] <- 99
```

In summary, we have three dimensions

```
assigned_levels <- vector(mode="list")
assigned_levels[["Ageband"]] <- c("ageband")
assigned_levels[["Gender"]] <- c("gender")
assigned_levels[["Exposure"]] <- c("exposure")
```

and the call to the function is as follows

```
output <- Cube(input = data_example,
               dimensions = c("Ageband","Gender","Exposure"),
               levels = assigned_levels,
               measures = c("N","age","followup"),
               computetotal = c("Ageband","Gender","Exposure"),
               statistics = assigned_statistics,
               summary_threshold = 100,
               order = assigned_order,
               proportion = proportion_rule
)

```

This example is stored [here](https://github.com/ARS-toscana/Cube/tree/main/example_02), and in particular the output is [this](https://github.com/ARS-toscana/Cube/blob/main/example_02/output/output.csv). Here are some examples of how to read the output
* The mean and standard deviation of age across exposure strata are stored, respectively, in age_mean and age_sd, when Gender-level_order == 99, Ageband_level_order == 99, 
   * across exposure strata: in the rows where Exposure_level_order == 1
   * in the whole study population: in the rows where Exposure_level_order == 99 
* The median of followup across exposure strata is stored in followup_median when Gender-level_order == 99, Ageband_level_order == 99, and
   * across exposure strata: in the rows where Exposure_level_order == 1
   * in the whole study population: in the rows where Exposure_level_order == 99 
* The proportion of women is stored in prop_Gender_N_99, when Gender-level_order == 1 and Ageband_level_order == 99, and 
   * across exposure strata: in the rows where Exposure_level_order == 1
   * in the whole study population: in the rows where Exposure_level_order == 99

Note that in this output we have <b>more</b> than what we need for a simple Table 1 across exposure strata: for example, we have the median of followup of women, and proportion of women, across strata of ageband, stored, respectively, in median_followup and prop_Gender_N_99, when Gender-level_order == 1, Ageband_level_order == 1, Exposure_level_order == 99, and Gender-label_value == "F".

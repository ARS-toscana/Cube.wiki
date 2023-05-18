# Cube

## Contents

* [Context](https://github.com/ARS-toscana/Cube/wiki#context)
* [Purpose](https://github.com/ARS-toscana/Cube/wiki#purpose)
* [Structure of input data](https://github.com/ARS-toscana/Cube/wiki#structure-of-input-data)
* [Structure of output data](https://github.com/ARS-toscana/Cube/wiki#structure-of-output-data)
* [Arguments of the function](https://github.com/ARS-toscana/Cube/wiki#arguments-of-the-function)
* [Examples](https://github.com/ARS-toscana/Cube/wiki#examples)



## Context

[Back to the Wiki Contents](https://github.com/ARS-toscana/Cube/wiki#contents)

The term ‘cube’ refers to the notion of  [OLAP cube](https://en.wikipedia.org/wiki/OLAP_cube). ‘OLAP’ is the acronym of On-Line Analytical Processing. In this context, a _dimension_ is a set of variables in hierarchical order. The set of variables in a dimension are called its <i>levels</i>. For instance, the dimension of “age” may contain 4 levels: age, age bands of 5 years, age bands of  10 years, all ages; a geographical dimension can contain 3 levels: city, province, country; the gender dimension contains two levels: genders separated, and all genders.  In this example, dimensions are captured by three variables: sex, city, age band, and each of them has associated as many variables as their levels.

This function is designed to aggregate numeric data over all combinations of levels of dimensions

## Purpose

Cube takes as input a dataset with observations labelled with a combination of the minimum levels of a set of predefined dimensions. Dimensions may be numeric or character variables. The function adds up specified numeric columns over all permutations of all levels of the dimensions, thus generating partial sums.

Indicators of the levels of aggregation are added to the output data set.


## Structure of input data

The input dataset contains two types of columns
* minimum level of each dimension
* numerical variables to be added up

The hierarchy of each dimension may be specified in the data as well, otherwise it may be specified in a separate dataset of list of list. In this example, we have one numerical variable; N, and three dimensions: Geography, Calendar Time, and Gender.

| N   | Location  | Year | Gender |
|-----|-----------|------|--------|
| 15  | New York  | 2020 | F      |
| 31  | New York  | 2020 | M      |
| 73  | New York  | 2021 | F      |
| 42  | New York  | 2021 | M      |
| 21  | Toronto   | 2020 | F      |
| 12  | Toronto   | 2020 | M      |
| 23  | Toronto   | 2021 | F      |
| 98  | Toronto   | 2021 | M      |
| 35  | Paris     | 2020 | F      |
| 43  | Paris     | 2020 | M      |
| 21  | Paris     | 2021 | F      |
| 87  | Paris     | 2021 | M      |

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


We must specify the hyerarchy for the three dimensions.

<i>Geography</i>

The first dimension is Geography and has three levels. The minimum level is stored in the dataset in the variable Location. The second level is called 'Country' and has three values: Canada, US and France. The values of Location are assigned to Country as follows: 
```
Country[['Canada']] = c('Toronto')
Country[['US']] = c('New York')
Country[['France']] = c('Paris')
``` 
The third level is 'Continent' and has two values: North America and Europe, and assignement is as follows: 
```
Continent[['North America']] = c('Canada','US')
Continent[['Europe']] = c('France')
```

<i>Calendar Time</i>

The second dimension is CalendarTime and has two levels.  The minimum level is stored in the dataset in the variable Year. The second level is called 'FiveYearPeriod', and includes one value: 2020-2021.

<i>Gender</i>

The Third dimension is Gender and has two levels.  The minimum level is stored in the dataset in a variable with the same name as the dimension, Gender. The second level is called 'AllGenders' and includes one value: All.

## Structure of output data

...

## Arguments of the function

```
output <- Cube(dataframe = input, 
				... = ...,
				... = ...,
				... = ...,
				... = ...
                    ) 
```

...

## Examples

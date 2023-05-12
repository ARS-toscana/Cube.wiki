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

The term ‘cube’ refers to the notion of  [OLAP cube](https://en.wikipedia.org/wiki/OLAP_cube). ‘OLAP’ is the acronym of On-Line Analytical Processing. In this context, a _dimension_ is a set of variables (also called levels) in hierarchical order. For instance, the dimension of “age” may contain 4 levels: age, age bands of 5 years, age bands of  10 years, all ages; a geographical dimension can contain 3 levels: city, province, country; the gender dimension contains two levels: genders separated, and all genders.  In this example, dimensions are captured by three variables: sex, city, age band, and each of them has associated variables as many variables as their levels.

This function is designed to aggregate numeric data over all combinations of levels of dimensions

## Purpose

...

## Structure of input data

...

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

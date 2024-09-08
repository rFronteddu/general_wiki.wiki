## Aggregators
The main idea behind an aggregate function is to take multiple inputs and return a single output.

The most common aggregate functions:
* AVG() - returns average value (you can use ROUND() to specify precision)
* COUNT() - returns number of values (simply returns the number of rows so we just use COUNT(*))
* MAX() - returns maximum value
* MIN() - returns minimum value
* SUM() - returns the sum of all values

Aggregate function calls happen only in the SELECT clause or the HAVING clause.

```
SELECT MIN(replacement_cost) FROM film;
```

```
SELECT MAX(replacement_cost), MIN(replacement_cost) FROM film;
```

```
SELECT ROUND(AVG(replacement_cost), 2) 
FROM film;
```

```
SELECT SUM(replacement_cost) 
FROM film;
```

## GROUP BY
GROUP BY allows us to aggregate columns per some category.

```
SELECT category_col, AGG(data_col)
FROM table
GROUP BY category_col
```





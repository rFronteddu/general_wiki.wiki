JOINS allows us to combine information from multiple tables.

## Creating an alias with the AS clause
The AS statement allows us to create an "alias" for a column or result.
* Note that the AS operator is executed at the end of a query, we cannot use the ALIAS inside a WHERE operator.

```
SELECT column AS new_name
FROM table
```

```
SELECT SUM(column) AS new_name
FROM table
```

## Different types of JOIN
* INNER JOINS
* OUTER JOINS
* FULL JOINS
* UNIONS

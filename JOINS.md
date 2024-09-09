* JOINS allows us to combine information from multiple tables.
* The main reason for the different JOIN types is to decide how to deal with information only present in one of the joined tables.

## INNER JOINS
An INNER JOIN will result with the set of records that match in both tables (A∩B).

```
SELECT * FROM table_a
INNER JOIN table_b
ON table_a.col_match = table_b.col_match
```

```
SELECT reg_id, logins.name, log_id
FROM registrations
INNER JOIN logins
ON registrations.name = logins.name
```

## OUTER JOINS
OUTER JOINS allow us to specify how to deal with values only present in one of the tables being joined.

## FULL JOINS
### Full Outer JOIN
Grab everything regardless of match (A∪B). Fill missing values with null.

```
SELECT * FROM table_a
FULL OUTER JOIN table_b
ON table_a.col_match = table_b.col_match
```

FULL OUTER JOIN can be qualified with a WHERE statement to get rows unique to either table (union without intersection).

```
SELECT * FROM table_a
FULL OUTER JOIN table_b
ON table_a.col_match = table_b.col_match
WHERE table_a.id IS null OR table_b.id IS null
```

### Left Outer JOIN

### Right Outer JOIN

## UNIONS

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

## FULL JOINS
### Full Outer JOIN
A∪B - A∩B

### Left Outer JOIN

### Right Outer JOIN

## UNIONS

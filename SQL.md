## CHEATSHEET
<img width="1072" alt="Screen+Shot+2016-04-17+at+12 22 49+PM" src="https://github.com/user-attachments/assets/55cfb472-a42e-41bc-b2fc-733d1207152b">

## SELECT
```
SELECT column_name FROM table_name
```

You can select multiple columns:
```
SELECT c1, c2, c3 FROM table_1
```

You can use * to select all the columns (only do this if you need all the columns):
```
SELECT * FROM table_1
```

## SELECT DISTINCT
Returns only distinct values on a column

```
SELECT DISTINCT column_name FROM table_name
```

## SELECT COUNT()
The COUNT function returns the number of input rows that match a specific condition of a query.

```
SELECT COUNT (column_name) FROM table_name
```

```
SELECT COUNT (DISTINCT column_name) FROM table_name
```
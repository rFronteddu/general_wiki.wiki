## Days between two dates
```
LocalDate retDate = LocalDate.of(retYear, retMonth, retDay);
LocalDate dueDate = LocalDate.of(dueYear, dueMonth, dueDay);

long days = ChronoUnit.DAYS.between(dueDate, retDate);
```
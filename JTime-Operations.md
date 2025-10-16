## Cumulative Days between two dates
```
LocalDate retDate = LocalDate.of(retYear, retMonth, retDay);
LocalDate dueDate = LocalDate.of(dueYear, dueMonth, dueDay);

long days = ChronoUnit.DAYS.between(dueDate, retDate);
```

## Detailed time delta breakdown
```
Period period = Period.between(startDate, endDate);
int days = period.getDays();  // This returns days part of the period
```

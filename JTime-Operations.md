## Cumulative Days between two dates
```
LocalDate startDate = LocalDate.of(2020, 1, 1);
LocalDate endDate = LocalDate.of(2020, 12, 31);

long days = ChronoUnit.DAYS.between(startDate , endDate);
```

## Detailed time delta breakdown
```
LocalDate startDate = LocalDate.of(2020, 1, 1);
LocalDate endDate = LocalDate.of(2020, 12, 31);
Period period = Period.between(startDate, endDate);
int days = period.getDays();  // This returns days part of the period
```

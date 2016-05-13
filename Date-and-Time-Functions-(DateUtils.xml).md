This provides some additional functions for working with Dates and to a certain extent Times.

**Unless specified, the functions listed below will be added to a new Date category.**

**Unit tests for all these functions in [DateUtils.Test](https://github.com/jdunkerley/AlteryxFormulaAddOns/tree/master/DateUtils.Test) folder.**

## MakeDate ##

**Syntax**: `MAKEDATE(Year, Month, Day)`

**Examples**:

- `MAKEDATE(2010, 1, 2)` *returns* `'2010-01-02'`

Creates a date from numerical inputs of `Year`, `Month` and `Day`.

- *Please note no sanity checking of the numerical inputs.*

## MakeTime ##

*Added to `Time` category*

**Syntax**: `MAKETIME(Hour, Minute, Second)`

**Examples**:

- `MAKETIME(12, 34, 56)` *returns* `'12:34:56'`

Creates a time from numerical inputs of `Hour`, `Minute` and `Second`.

- *Please note no sanity checking of the numerical inputs.*

## MakeDateTime ##

*Added to `DateTime` category*

**Syntax**: `MAKEDATETIME(Year, Month, Day, Hour, Minute, Second)`

**Examples**:

- `MAKEDATETIME(2010, 1, 2, 12, 34, 56)` *returns* `'2010-01-02 12:34:56'`

Creates a date and time from numerical inputs of `Year`, `Month`, `Day`, `Hour`, `Minute` and `Second`.

- *Please note no sanity checking of the numerical inputs.*

## ToDate ##

**Syntax**: `TODATE(DateTime)`

**Examples**:

- `TODATE('2010-12-31')` *returns* `2010-12-31`
- `TODATE('2010-12-31 11:22:33')` *returns* `2010-12-31`

Truncates a `DateTime` value to a `Date`

- Only sanity checking is on the length of the field past. If not 10 (a Date) or 19 (a DateTime), returns `NULL`.

## ToDateTime ##

**Syntax**: `TODATETIME(Date)`

**Examples**:

- `TODATETIME('2010-12-31')` *returns* `2010-12-31 00:00:00`
- `TODATETIME('2010-12-31 11:22:33')` *returns* `2010-12-31 11:22:33`

Appends Midnight to a `Date` to create a `DateTime` value

- Only sanity checking is on the length of the field past. If not 10 (a Date) or 19 (a DateTime), returns `NULL`.

## Day ##

**Syntax**: `DAY(DateTime)`

**Examples**:

- `DAY('2010-12-31')` *returns* `31`
- `DAY('2010-12-31 11:22:33')` *returns* `31`

Returns the day of the month as a number (1 - 31).

## Month ##

**Syntax**: `MONTH(DateTime)`

**Examples**:

- `MONTH('2010-12-31')` *returns* `1`
- `MONTH('2010-12-31 11:22:33')` *returns* `12`

Returns the month as a number (1 - 12).

## Year ##

**Syntax**: `YEAR(DateTime)`

**Examples**:

- `YEAR('2010-12-31')` *returns* `2010`
- `YEAR('2010-12-31 11:22:33')` *returns* `2010`

Returns the four digit year as number.

## WeekDay ##

**Syntax**: `WEEKDAY(DateTime)`

**Examples**:

- `WEEKDAY('2010-12-31')` *returns* `5` *(Friday)*
- `WEEKDAY('2010-12-31 11:22:33')` *returns* `5` *(Friday)*
- `WEEKDAY('2012-01-01')` *returns* `0` *(Sunday)*

Returns the day of the week represented as a number: 0 - Sunday through to 6 - Saturday.

## Quarter ##

**Syntax**: `QUARTER(DateTime)`

**Examples**:

- `QUARTER('2010-12-31')` *returns* `4`
- `QUARTER('2010-12-31 11:22:33')` *returns* `4`
- `QUARTER('2010-01-31')` *returns* `1`

Returns the quarter of the date as a number (1 - 4).

## OrdinalDay ##

**Syntax**: `ORDINALDAY(DateTime)`

**Examples**:

- `ORDINALDAY('2010-12-31')` *returns* `31`
- `ORDINALDAY('2010-12-31 11:22:33')` *returns* `31`

Returns the day of the year as a number (1 - 366).

#### Period Start and End

- `WeekStart`: Get first Sunday before or equal to date
- `WeekEnd`: Get first Saturday after or equal to date
- `MonthStart`: Get First Day of Month
- `MonthEnd`: Get Last Day of Month
- `QuarterStart`: Get First Day of Quarter
- `QuarterEnd`: Get Last Day of Quarter
- `YearStart`: Get First Day of Year
- `YearEnd`: Get Last Day of Year

#### Other Date Functions

- `DateAdd`: Equivalent to [DateTimeAdd](http://downloads.alteryx.com/Alteryx8.6.2/WebHelp/Reference/DateTimeFunctions.htm) but returning a Date
- `BusinessDays`: Number of weekdays between two dates
- `IsLeapYear`: Is a year a leap year *(takes a year not a date as an input use `IsLearYear(Year([Date])`)*
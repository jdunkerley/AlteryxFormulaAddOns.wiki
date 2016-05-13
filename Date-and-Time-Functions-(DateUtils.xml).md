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



#### Date Part Functions (returns numbers)

- `Day`: Get the day of the Month [1-31]
- `Month`: Gets the month number [1-12]
- `Year`: Gets the four digit year
- `WeekDay`: Gets the day of the week [Sunday (0) through to Saturday (6)]
- `Quarter`: Gets the quarter of the date [1-4]
- `OrdinalDay`: Gets the day of the year [1-366]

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

**Syntax**: `MODULO(Number, Divisor)`

**Examples**:

- `MODULO(1, 2)` *returns* 1
- `MODULO(2.25, 1.5)` *returns* 0.75

Version of the MOD function allowing for floating point numbers.

- If either `Modulo` or `Divisor` are `NULL`, returns `NULL`.
- If `Divisor` is 0, then result will be `NULL`.

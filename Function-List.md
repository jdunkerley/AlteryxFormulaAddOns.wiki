### [[MiscUtils|Miscellaneous-Functions-(MiscUtils.xml)]]

General functions

- [IfNull](Miscellaneous-Functions-(MiscUtils.xml)#ifnull): If first value is null return second
- [Coalesce](Miscellaneous-Functions-(MiscUtils.xml)#coalesce): Given list of values return first non null value

### [[MathUtils|Math-Functions-(MathUtils.xml)]]

Math based functions that I havent got a better home for!

- [Modulo](Math-Functions-(MathUtils.xml)#modulo): General Double Based Modulo function
- [HexBinX](Math-Functions-(MathUtils.xml)#hexbinx): Given an X,Y point and optional radius, get X co-ordinate of hexagonal bin's centre
- [HexBinY](Math-Functions-(MathUtils.xml)#hexbiny): Given an X,Y point and optional radius get Y co-ordinate of hexagonal bin's centre 
- [Rand_Triangular](Math-Functions-(MathUtils.xml)#rand_triangular): Given a uniform random number transform into a triangular distributed random
- [Avg](Math-Functions-(MathUtils.xml)#avg): Average of a list of values ignoring `NULL`
- [Count](Math-Functions-(MathUtils.xml)#count): Count of a list of values ignoring `NULL`
- [Sum](Math-Functions-(MathUtils.xml)#sum): Sum of a list of values ignoring `NULL`

### DateUtils

Some useful date functions. 

#### Date Time Creation Functions (Currently Just Concatenation)

- `MakeDate`: Create a new date from Year, Month, Day
- `MakeTime`: Create a new time from Hour, Minute, Second
- `MakeDateTime`: Create a new `DateTime` from Year, Month, Day, Hour, Minute, Second
- `ToDate`: Truncate a `DateTime` to a `Date`
- `ToDateTime`: Appends midnight to a `Date` to create a `DateTime`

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

### [[StringUtils|String-Functions-(StringUtils.xml)]]

String manipulation

- [LeftPart](String-Functions-(StringUtils.xml)#leftpart): Gets the text before the first instance of a separator
- [RightPart](String-Functions-(StringUtils.xml)#rightpart): Gets the text after the first instance of a separator
- [Split](String-Functions-(StringUtils.xml)#split): Splits a string into tokens and then returns the specified instance

#### Retired Functions

*Alteryx has incorporated these into the v10 code base so not needed there.
If running in older versions un-comment the Xml*

- [StartsWith](String-Functions-(StringUtils.xml)#startswith): Does a string start with another
- [EndsWith](String-Functions-(StringUtils.xml)#endswith): Does a string end with another
- [Contains](String-Functions-(StringUtils.xml)#contains): Is a string in another


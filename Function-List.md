### [[MiscUtils|Miscellaneous-Functions-(MiscUtils.xml)]]

A few additional general methods for data preparation.

- [IfNull](Miscellaneous-Functions-(MiscUtils.xml)#ifnull): If first value is null return second
- [Coalesce](Miscellaneous-Functions-(MiscUtils.xml)#coalesce): Given list of values return first non null value

### [[MathUtils|Math-Functions-(MathUtils.xml)]]

Math based functions that I havent got a better home for!

- [Modulo](Math-Functions-(MathUtils.xml)#modulo): General Double Based Modulo function
- [HexBinX](Math-Functions-(MathUtils.xml)#hexbinx): Given an X, Y point and optional radius, get X coordinate of hexagonal bin's center
- [HexBinY](Math-Functions-(MathUtils.xml)#hexbiny): Given an X, Y point and optional radius, get Y coordinate of hexagonal bin's center
- [Rand_Triangular](Math-Functions-(MathUtils.xml)#rand_triangular): Given a uniform random number transform into a triangular distributed random
- [Avg](Math-Functions-(MathUtils.xml)#avg): Average of a list of values ignoring `NULL`
- [Count](Math-Functions-(MathUtils.xml)#count): Count of a list of values ignoring `NULL`
- [Sum](Math-Functions-(MathUtils.xml)#sum): Sum of a list of values ignoring `NULL`
- [Deg](Math-Functions-(MathUtils.xml)#deg): Convert radians to degrees
- [Rad](Math-Functions-(MathUtils.xml)#rad): Convert degrees to radians
- [NormDist](Math-Functions-(MathUtils.xml)#normdist): Compute PDF or CDF on Normal distribution
- [NormInv](Math-Functions-(MathUtils.xml)#norminv): Compute inverse CDF on Normal distribution
- [LogNormDist](Math-Functions-(MathUtils.xml)#lognormdist): Compute PDF or CDF on Log Normal distribution
- [LogNormInv](Math-Functions-(MathUtils.xml)#lognorminv): Compute inverse CDF on Log Normal distribution
- [TDist](Math-Functions-(MathUtils.xml)#tdist): Compute two-tailed probability on a Student T distribution
- [TInv](Math-Functions-(MathUtils.xml)#tinv): Compute inverse CDF on Normal distribution
- [ChiDist](Math-Functions-(MathUtils.xml)#chidist): Compute PDF or CDF on Log Normal distribution
- [ChiInv](Math-Functions-(MathUtils.xml)#chiinv): Compute inverse CDF on Log Normal distribution
- [Phi](Math-Functions-(MathUtils.xml)#phi): Returns the Golden Ration constant

### [[DateUtils|Date-and-Time-Functions-(DateUtils.xml)]]

Some additional functions for working with Dates and to a certain extent Times.

#### Date Time Creation Functions (Currently Just Concatenation)

- [MakeDate](Date-and-Time-Functions-(DateUtils.xml)#makedate): Create a new date from Year, Month, Day
- [MakeTime](Date-and-Time-Functions-(DateUtils.xml)#maketime): Create a new time from Hour, Minute, Second
- [MakeDateTime](Date-and-Time-Functions-(DateUtils.xml)#makedatetime): Create a new `DateTime` from Year, Month, Day, Hour, Minute, Second
- [ToDate](Date-and-Time-Functions-(DateUtils.xml)#todate): Truncate a `DateTime` to a `Date`
- [ToDateTime](Date-and-Time-Functions-(DateUtils.xml)#todatetime): Appends midnight to a `Date` to create a `DateTime`

#### Date Time Parse Functions

- [DateFromMDY](Date-and-Time-Functions-(DateUtils.xml)#datefrommdy): Parse a string in Month Day Year format to a Date (copes without leading 0s and different separators)
- [DateFromDMY](Date-and-Time-Functions-(DateUtils.xml)#datefromdmy): Parse a string in Day Month Year format to a Date (copes without leading 0s and different separators)

#### Date Part Functions (returns numbers)

- [Day](Date-and-Time-Functions-(DateUtils.xml)#day): Gets the day of the Month [1-31]
- [Month](Date-and-Time-Functions-(DateUtils.xml)#month): Gets the month number [1-12]
- [Year](Date-and-Time-Functions-(DateUtils.xml)#year): Gets the four digit year
- [WeekDay](Date-and-Time-Functions-(DateUtils.xml)#weekday): Gets the day of the week [Sunday (0) through to Saturday (6)]
- [Quarter](Date-and-Time-Functions-(DateUtils.xml)#quarter): Gets the quarter of the date [1-4]
- [OrdinalDay](Date-and-Time-Functions-(DateUtils.xml)#ordinalday): Gets the day of the year [1-366]

#### Time Part Functions (returns numbers)

- [Hour](Date-and-Time-Functions-(DateUtils.xml)#hour): Gets the hour of the time [0-23]
- [Minute](Date-and-Time-Functions-(DateUtils.xml)#minute): Gets the minute of the time [0-59]
- [Second](Date-and-Time-Functions-(DateUtils.xml)#second): Gets the second of the time [0-59]

#### Period Start and End

- [WeekStart](Date-and-Time-Functions-(DateUtils.xml)#weekstart): Gets the first Sunday before or equal to date
- [WeekEnd](Date-and-Time-Functions-(DateUtils.xml)#weekend): Gets the first Saturday after or equal to date
- [MonthStart](Date-and-Time-Functions-(DateUtils.xml)#monthstart): Gets the first day of the month containing the date
- [MonthEnd](Date-and-Time-Functions-(DateUtils.xml)#monthend): Gets the last day of month containing the date
- [QuarterStart](Date-and-Time-Functions-(DateUtils.xml)#quarterstart): Gets the first day of the quarter containing the date
- [QuarterEnd](Date-and-Time-Functions-(DateUtils.xml)#quarterend): Gets the last day of the quarter containing the date
- [YearStart](Date-and-Time-Functions-(DateUtils.xml)#yearstart): Gets the first day of the year containing the date
- [YearEnd](Date-and-Time-Functions-(DateUtils.xml)#yearend): Gets the last day of the year containing the date

#### Other Date Functions

- [DateAdd](Date-and-Time-Functions-(DateUtils.xml)#dateadd): Equivalent to [DateTimeAdd](http://downloads.alteryx.com/Alteryx8.6.2/WebHelp/Reference/DateTimeFunctions.htm) but returning a Date
- [BusinessDays](Date-and-Time-Functions-(DateUtils.xml)#businessdays): Number of weekdays between two dates
- [IsLeapYear](Date-and-Time-Functions-(DateUtils.xml)#isleapyear): Is a year a leap year *(takes a year not a date as an input use `IsLearYear(Year([Date])`)*

### [[StringUtils|String-Functions-(StringUtils.xml)]]

A few extension methods for working with strings.

- [LeftPart](String-Functions-(StringUtils.xml)#leftpart): Gets the text before the first instance of a separator
- [RightPart](String-Functions-(StringUtils.xml)#rightpart): Gets the text after the first instance of a separator
- [Split](String-Functions-(StringUtils.xml)#split): Splits a string into tokens and then returns the specified instance

### Generator Functions

A set of functions used for creating values

- [RandomString](String-Functions-(StringUtils.xml)#randomstring): Creates a random string from a template
- [RandomIPAddress](String-Functions-(StringUtils.xml)#randomipaddress): Creates a random IP address, can be contrained by a CIDR range
- [RandomItem](String-Functions-(StringUtils.xml)#randomitem): Picks a random item from the list of parameters

#### Retired Functions

- [StartsWith](String-Functions-(StringUtils.xml)#startswith): Does a string start with another
- [EndsWith](String-Functions-(StringUtils.xml)#endswith): Does a string end with another
- [Contains](String-Functions-(StringUtils.xml)#contains): Is a string in another


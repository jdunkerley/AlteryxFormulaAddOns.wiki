This provides some additional math functions.

**Unless specified, the functions listed below will be added to the Math category.**

**Unit tests for all these functions in [MathUtils.Test](https://github.com/jdunkerley/AlteryxFormulaAddOns/tree/master/MathUtils.Test) folder.**

## Modulo ##

**Syntax**: `MODULO(Number, Divisor)`

**Examples**:

- `MODULO(1, 2)` *returns* 1
- `MODULO(2.25, 1.5)` *returns* 0.75

Version of the MOD function allowing for floating point numbers.

- If either `Modulo` or `Divisor` are `NULL`, returns `NULL`.
- If `Divisor` is 0, then result will be `NULL`.

## HEXBINX ##

*Added to `Spatial` category*

*C++ Function - HexBinX*

**Syntax**: `HEXBINX(PointX, PointY, Radius)`

**Examples**:

- `HEXBINX(0, 0)` *returns* `0`
- `HEXBINX(1, 1)` *returns* `1.5`
- `HEXBINX(1, 1, 2)` *returns* `0`

Given a point (X, Y), returns the X co-ordinate of the center of hexagonal bin containing the point.

- An optional third parameter, allows the size of the Hexagon to be changed (defaults to 1).
- Reproduces Tableau HEXBINX function.
- Based on the d3.js implementation but rotated by 90 degrees.
- If `PointX` or `PointY` is `NULL`, returns `NULL`.
- If `Radius` is `NULL`, uses 1.

## HEXBINY ##

*Added to `Spatial` category*

*C++ Function - HexBinY*

**Syntax**: `HEXBINY(PointX, PointY, Radius)`

**Examples**:

- `HEXBINY(0, 0)` *returns* `0`
- `HEXBINY(1, 1)` *returns* `0.866025`
- `HEXBINY(1, 1, 2)` *returns* `0`

Given a point (X, Y), returns the Y co-ordinate of the center of hexagonal bin containing the point.

- An optional third parameter, allows the size of the Hexagon to be changed (defaults to 1).
- Reproduces Tableau HEXBINY function.
- Based on the d3.js implementation but rotated by 90 degrees.
- If `PointX` or `PointY` is `NULL`, returns `NULL`.
- If `Radius` is `NULL`, uses 1.

## RAND_TRIANGULAR ##

## AVG ##

*C++ Function - Average*

**Syntax**: `AVG(Value1, Value2, ...)` *Takes variable number of parameters.*

- All parameters must be numeric type.
- Minimum of 2 parameters, but can be as many as you need.
- If all parameters are null, returns `NULL`.

## COUNT ##

*C++ Function - Count*

**Syntax**: `COUNT(Value1, Value2, ...)` *Takes variable number of parameters.*

- Minimum of 2 parameters, but can be as many as you need.
- If all parameters are null, returns 0.

## SUM ##

*C++ Function - Sum*

**Syntax**: `SUM(Value1, Value2, ...)` *Takes variable number of parameters.*

- All parameters must be numeric type
- Minimum of 2 parameters, but can be as many as you need.
- If all parameters are null, returns 0.

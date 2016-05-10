# String Utils #

This provides a few extension methods for working with strings within Alteryx. As Alteryx represents Dates, Times and DateTimes as strings they can also be used on those types.

**All functions will be added to the String category in the function list.**

## LeftPart ##

**Syntax**: `LEFTPART([Text], [Delimiter])`

Gets the part of `Text` before the `Delimiter`. 

- The `Delimiter` can be longer than a single character.
- If `Text` is `NULL`, then the function will return `NULL`.
- If `Delimiter` is `NULL` or an empty string, then the `Text` value will be returned.
- If `Delimiter` is not found within the `Text`, the the whole `Text` value will be returned.

## RightPart ##

**Syntax**: `RIGHTPART([Text], [Delimiter])`

Gets the part of `Text` after the `Delimiter`. 

- The `Delimiter` can be longer than a single character.
- If `Text` is `NULL`, then the function will return `NULL`.
- If `Delimiter` is `NULL` or an empty string, then the `Text` value will be returned.
- If `Delimiter` is not found within the `Text`, the the whole `Text` value will be returned.

## Split ##
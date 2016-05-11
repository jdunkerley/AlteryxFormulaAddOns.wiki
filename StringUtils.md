This provides a few extension methods for working with strings within Alteryx. As Alteryx represents Dates, Times and DateTimes as strings they can also be used on those types.

**All functions will be added to the String category in the function list.**

## LeftPart ##

**Syntax**: `LEFTPART([Text], [Delimiter])`

**Examples**:
- `LEFTPART('Hello World',' ')` *returns* `'Hello'`
- `LEFTPART('Hello',' ')` *returns* `'Hello'`
- `LEFTPART('This is some text',' is ')` *returns* `'This'`

Gets the part of `Text` before the `Delimiter`. 

- The `Delimiter` can be longer than a single character.
- If `Text` is `NULL`, then the function will return `NULL`.
- If `Delimiter` is `NULL` or an empty string, then the `Text` value will be returned.
- If `Delimiter` is not found within the `Text`, the the whole `Text` value will be returned.

## RightPart ##

**Syntax**: `RIGHTPART([Text], [Delimiter])`

**Examples**:
- `RIGHTPART('Hello World',' ')` *returns* `'World'`
- `RIGHTPART('Hello',' ')` *returns* `'Hello'`
- `RIGHTPART('This is some text',' is ')` *returns* `'some text'`

Gets the part of `Text` after the `Delimiter`. 

- The `Delimiter` can be longer than a single character.
- If `Text` is `NULL`, then the function will return `NULL`.
- If `Delimiter` is `NULL` or an empty string, then the `Text` value will be returned.
- If `Delimiter` is not found within the `Text`, the the whole `Text` value will be returned.

## Split ##

# Deprecated Functions #

The following functions have been added to Alteryx in version 10. They are still contained within the [StringUtils.xml](https://github.com/jdunkerley/AlteryxFormulaAddOns/blob/master/StringUtils.xml) but commented out. Should you wish to use these functions just uncomment the sections in the XML. 

## Contains ##

**Syntax**: `CONTAINS([Text], [Target])`

Returns `TRUE` if `Target` is contained in `Text`.

- If both `Text` and `Target` are `NULL`, returns true.
- If `Text` is `NULL` and `Target` is not, then the function will return false.
- If `Target` is `NULL` or an empty string, and `Text` is not, returns true.

## StartsWith ##

## EndsWith ##
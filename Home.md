> A simple extension that makes it easy to manipulate NSDecimalNumber!
# Features
* Simplify rounding operations in NSDecimalnumber.
* Extends the conversion of common data types to NSDecimalNumber.
* The custom operator enables `+` `-` `*` `/` `>` `>=` `<` `<=` `==` to be used directly on NSDecimalNumber.
# Start with KyoDecimalNumber
### Round
You can provide the reserved number of decimal places and specify whether the data type returned is String or NSDecimalNumber.

    var price = NSDecimalNumber(string: "15.54321")
    //NSDecimalNumber -> 15.54
    price = price.roundUp()
    //String -> 15.54
    var strPrice: String = price.roundUp()
    //String -> 15.5
    strPrice = price.roundUp(fractionNum: 1)
    //String -> 15.54
    let string = price.roundUp(type: String.self)
    //NSDecimalNumber -> 15.54
    let decimalNumber = price.roundUp(type: NSDecimalNumber.self)

### Conversion
Currently supports `NSNumber` `String` `Float` `Double` `Bool` `Int` `UInt` `Int8` `Int16` `Int32` `Int64`  conversion to NSDecimalNumber.
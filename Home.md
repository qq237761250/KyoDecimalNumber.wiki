> A simple extension that makes it easy to manipulate NSDecimalNumber!
# Features
* Simplify rounding operations in NSDecimalnumber.
* Extends the conversion of common data types to NSDecimalNumber.
* The custom operator enables `+` `-` `*` `/` `>` `>=` `<` `<=` `==` to be used directly on NSDecimalNumber.
# Start with KyoDecimalNumber
### Round
You can provide the reserved number of decimal places and specify whether the data type returned is String or NSDecimalNumber.

```swift
var price = NSDecimalNumber(string: "15.54321")
price = price.roundUp()  //NSDecimalNumber -> 15.54
var strPrice: String = price.roundUp()  //String -> 15.54
strPrice = price.roundUp(fractionNum: 1)  //String -> 15.5
let string = price.roundUp(type: String.self)  //String -> 15.54
let decimalNumber = price.roundUp(type: NSDecimalNumber.self)  //NSDecimalNumber -> 15.54
```

### Conversion
Currently supports `NSNumber` `String` `Float` `Double` `Bool` `Int` `UInt` `Int8` `Int16` `Int32` `Int64`  conversion to NSDecimalNumber.

```swift
let number: NSNumber = NSNumber(value: 32)
let fromNumber = number.decimalNumber()
let string: String = "32"
let fromString = string.decimalNumber()
let float: Float = 32.22
let fromFloat = float.decimalNumber()
let double: Double = 32.22
let fromDouble = double.decimalNumber()
let bool: Bool = true
let fromBool = bool.decimalNumber()
let int: Int = 32
let fromInt = int.decimalNumber()
let uint: UInt = 32
let fromUInt = uint.decimalNumber()
let int8: Int8 = 32
let fromInt8 = int8.decimalNumber()
let int16: Int16 = 32
let fromInt16 = int16.decimalNumber()
let int32: Int32 = 32
let fromInt32 = int32.decimalNumber()
let int64: Int64 = 32
let fromInt64 = int64.decimalNumber()
```

### Custom Operator
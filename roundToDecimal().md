##Description
Similar to the regular Math.round(), this function rounds a number.  However, the Math.round() function rounds to the nearest integer.  This function takes a parameter defining what decimal to round it too.

##Parameters

    Math.roundToDecimal(number, decimalPoint);

The decimalPoint variable is set by typing the place you want to round to as a number.  To round to the nearest tenth, set the variable to 10.  For nearest hundredth, set the variable to 100, and for thousandth, set to 1000.  This pattern works with any number as long as it is to the power of 10.

##Example

    var answer = Math.roundToDecimal(5.7543543, 100);

Since this is rounding to the nearest hundredth, the variable answer would equal 5.74.

##History
Added in Version 1.1
Improved in Version 1.1.1
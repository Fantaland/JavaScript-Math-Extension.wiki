##Description
Similar to degToRad() and radToDeg(), this function can do degrees to radius and radius to degrees.  Essentially, it is both of the functions put into one function.

##Parameters
The function takes two parameters.

    Math.degRadConversion(number, conversionType);

Conversion type can be set to 0 or the string 'degToRad' to convert the number to radians.
If the type is set to 1 or the string 'radToDeg', the number will be converted to degrees.

##Example

    var answer = Math.degRadConversion(10, 'degToRad');
    var answer2 = Math.degRadConversion(1, 'radToDeg');

The variable answer would be 10 degrees converted to radians.
The variable answer2 would be 1 radian converted to degrees.

    var answer = Math.degRadConversion(10, 0);
    var answer2 = Math.degRadConversion(1, 1);

This example is showing the same thing as the one above, but instead of strings to determine the conversion, the numbers 1 and 0 are used.

##History
Added in Version 1.1
This page describes construction of math expressions for math modifier.

# Math

Thanks to the math modifier, you can apply math equations to camera fixtures. The syntax of those math equations are quite simple. Math equations constist out of following elements:

* Constant values – `1`, `2`, `0.5`, `-10.32` or any other number
* Operators – addition, subtraction, etc.
* Variables
* Groups – a pair of parenthesis which groups calculation
* Functions – a unit that accepts zero or more inputs (arguments) and returns an output

Example of a math expression:

    value + sin((t + pt) / 20) * 0.5

* `20` and `0.5` are constant values
* `+`, `/` and `*` are operators
* `value`, `t` and `pt` are variables
* `(t + pt)` is a group
* `sin(...)` is a function

Constant values need no explanation, but other elements do.

## Operators

Math expression supports following operators:

|Representation|Precendence value|Description|
|--------------|-----------------|-----------|
|`+`|1|Addition operator|
|`-`|1|Subtraction operator|
|`*`|2|Multiplication operator|
|`/`|2|Division operator|
|`%`|2|Modulo operator, which is also known as remainder of division (i.e. `21 % 5 = 1`)|
|`^`|3|Power operator (i.e. `2^4 = 2 * 2 * 2 * 2`, `4^0.5 = sqrt(4) = 2`)|

Besides their own operations, operators also affect the order of calculations. Every operator has its own value of precendence. During the operator comparison, if the precendence value of right operator is greater, then right operator is getting calculated before left operator, otherwise left operator gets executed before right.

Here is an example of how it works. For better comprehension, the end result is getting grouped. An example of right operator having greater precendence value:

    1 + 2 * 3
      =
    (1 + (2 * 3))

An example of left operator having greater precendence value:

    1 * 2 + 3
      =
    ((1 * 2) + 3)

And finally, an example of both operators having same precendence value:

    1 + 2 + 3
      = 
    ((1 + 2) + 3)

## Variables

Variables allow you to use some values passed by the math modifier. Here is the list of supported variables within math modifier.

### General variables

* `PI` – Pi (π)
* `E` – Euler's number

### Input

These variables are directly taken from fixture's result.

* `x` – X coordinate of camera's position.
* `y` – Y coordinate of camera's position.
* `z` – Z coordinate of camera's position.
* `yaw` – camera's yaw.
* `pitch` – camera's pitch.
* `roll` – camera's roll.
* `fov` – camera's Field-Of-View.
* `value` – this variable is takes whatever value is currently getting processed, based on the toggle bar under math expression textfield. For example, if in math modifier, `Yaw` and `Pitch` are toggled, `value` variable will become first `yaw`, and then `pitch` (consequently).

### Time and progress

These variables below signify of how far the camera playback into the camera profile.

* `t` – how many ticks passed since beginning of camera playback.
* `o` – how many ticks passed since current camera fixture.
* `d` – how long (in ticks) current camera fixture is.
* `pt` – partial tick, basically how far rendering into the update tick (from `0.0` to `1.0`). This variable is needed for interpolation (and smoothing).
* `p` – sum of `t` and `pt` variables.

## Groups

Groups are quite simple, they're grouping the calculation and giving that expression a higher precendence value over other operators, so if you need to isolate some calculation, you can group your calculations.

## Functions

With usage of functions you can process variables or constant values into something else. Math modifier supports following functions:

|Name|Description|
|----|-----------|
|`abs(x)`|Absolute value function, basically always returns a positive `x`.|
|`clamps(x,min,max)`|Limits `x` between `min` and `max`.|
|`cos(x)`|Cosine of `x`|
|`floor(x)`|Rounds `x` to bottom (i.e. removing numbers after floating point). Using `floor(x)` you can derive `round(x) = floort(x + 0.5)` and `ceil(x) = floor(x + 1)`.|
|`sin(x)`|Sine of `x`|
|`random([range/start],[end],[seed])`|Returns a random number. See the section below for more information.|

If you have any suggestions for variables or functions, feel free to create an issue describing a list of variables/functions you want to be added to math expressions.

### About `random()`

All arguments in `random()` function are optional, so there are four scenarios of what it could return, but all of them will be pseudo random numbers:

* If no arguments were provided, it will return a random number between `0` and `1` every time.
* If `range/start` argument passed, it will return a value between `0` and `range/start`. 
* If `range/start` and `end` arguments were passed, a random value between `range/start` and `end` will be returned. 
* Finally, if all arguments were provided, then a seeded (meaning for every seed there will be the same random number) random value will be returned between `range/start` and `end`. `seed` accepts only integer (`long`) values, so make sure to multiply `seed` by 10 of any power (`10^2`, `10^3`, etc.) to get more rapid random results if you use variables such as `p`.
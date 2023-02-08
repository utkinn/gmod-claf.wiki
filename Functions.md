# Functions
List of all CLAF functions.

## New functions ([`lib.lua`](https://github.com/javabird25/gmod-claf/blob/master/lua/claf/lib.lua), [`enums.lua`](https://github.com/javabird25/gmod-claf/blob/master/lua/claf/enums.lua))
* [`Hook()`](Hook): improved `hook.Add()`
* [`ErrorIfNil()`](ErrorIfNil): throws error if `nil` passed to it
* [`Enum()`](Enum): create an enum
* [`Flags()`](Flags): create a flag set
* [`TODO()`](TODO): throw error 'not implemented'
* [`Signal()`](Signal): short version of `net.Start(); net.Send()`
* [`net.QuickMsg()`](net_QuickMsg): short version of `net.Start(); net.Write...(); net.Send()`
* [`IsEven()`](IsEven): is the passed number even?
* [`IsOdd()`](IsOdd): is the passed number odd?
* [`Try()`](Try): handle errors in a code block
* `f()`: deprecated, renamed to [`fmt()`](fmt)
* [`fmt()`](fmt): substitute values in strings

## Aliases ([`aliases.lua`](https://github.com/javabird25/gmod-claf/blob/master/lua/claf/aliases.lua))
Functions that just call another functions.
* [`Entity:GetHealth()`](Entity_GetHealth)
* [`Player:IsAlive()`](Player_IsAlive)
* [`Player:GetArmor()`](Player_GetArmor)
* [`Run()`](Run)

## Functional programming ([`functional.lua`](https://github.com/javabird25/gmod-claf/blob/master/lua/claf/functional.lua), [`pipe.lua`](https://github.com/javabird25/gmod-claf/blob/master/lua/claf/pipe.lua))
Means of functional programming for making your code easier and shorter.

* [`Take()`](Take)
* [`TakeWhile()`](TakeWhile)
* [`TakeRight()`](TakeRight)
* [`TakeRightWhile()`](TakeRightWhile)
* [`Drop()`](Drop)
* [`DropWhile()`](DropWhile)
* [`DropRight()`](DropRight)
* [`DropRightWhile()`](DropRightWhile)
* [`Map()`](Map)
* [`Filter()`](Filter)
* [`FilterKeyed()`](FilterKeyed)
* [`Reduce()`](Reduce)
* [`Sum()`](Sum)
* [`Any()`](Any)
* [`All()`](All)
* [`None()`](None)
* [`Count()`](Count)
* [`One()`](One)
* [`Few()`](Few)
* [`Zip()`](Zip)
* [`Flatten()`](Flatten)
* [`Max()`](Max)
* [`Min()`](Min)
* [`First()`](First)
* [`Last()`](Last)
* [`Sorted()`](Sorted)
* [`SortedDesc()`](SortedDesc)
* [`Reversed()`](Reversed)
* [`Pipe()`](Pipe)

## Assertions ([`assertions.lua`](https://github.com/javabird25/gmod-claf/blob/master/lua/claf/assertions.lua))
Assertions are the instructions which check conditions and throw errors if they're false. This is handy in automatic tests.
* [`assertNot()`](assertNot)
* [`assertNotNil()`](assertNotNil)
* [`assertNil()`](assertNil)
* [`assertError()`](assertError)
* [`assertNoError()`](assertNoError)

[Function page template](Function_page_template)  
[Function signature hint](Function_signature_hint)
<!-- Entry template
* [`()`]()
 -->

* [Home](Home)
* [Functions](Functions)
    * Helpers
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

    * Aliases
    
        * [`Entity:GetHealth()`](Entity_GetHealth)
        * [`Player:IsAlive()`](Player_IsAlive)
        * [`Player:GetArmor()`](Player_GetArmor)
        * [`Run()`](Run)

    * Functional programming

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

    * Assertions

        * [`assertNot()`](assertNot)
        * [`assertNotNil()`](assertNotNil)
        * [`assertNil()`](assertNil)
        * [`assertError()`](assertError)
        * [`assertNoError()`](assertNoError)
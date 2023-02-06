```lua
Try(try: function, catch: function[string](optional), finally: function(optional))
Try(clauses: {try = function, catch = function | nil, finally = function | nil})
```

Runs the `try` function. If an error occurs during the execution, `catch` is called and error message is passed as a parameter. `finally` function is always ran regardless of any errors.

## Example
```lua
local badThing = nil

function getName(thing)
    return thing.name
end

-- "Classic" syntax
Try(function()
    getName(badThing)    -- error!
end,
-- catch
function(errorMessage)
    print 'something went wrong: '..errorMessage
end)

-- Table call syntax
Try {
    function()
        getName(badThing)    -- error!
    end,
    catch = function(errorMessage)
        print 'something went wrong: '..errorMessage
    end
}
```

Demonstrating `finally` block:

```lua
-- "Classic" syntax
Try(function()
    openFile 'users.db'    -- Imaginary file open function. Throws error if file can't be open.

   -- use file
end,
-- catch
function()
    print "can't open user database"
end,
-- finally
function()
    closeFile 'users.db'
end)

-- Table call syntax
Try {
    function()
        openFile 'users.db'    -- Imaginary file open function. Throws error if file can't be open.

        -- use file
    end,
    catch = function()
        print "can't open user database"
    end,
    finally = function()
        closeFile 'users.db'
    end
}
```

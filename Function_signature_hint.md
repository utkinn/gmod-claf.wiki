Signature element         | Meaning, examples
--------------------------|--------------------------------------------
`any`                     | `1`, `'foo'`, `false`, `{}`, `Entity(1)`... 
`number`                  | `1`, `-2`, `0.54`
`string`                  | `'abc'`
`bool`                    | `true`, `false`
`function`                | `function() --[[code]] end`
`function[any]`           | `function(smth) --[[code]] end`
`function[any, bool]`     | `function(smth, boolean) --[[code]] end`
`function[number -> any]` | `function(num) --[[code]]; return bar end`
`function[-> any]`        | `function() --[[code]]; return boo end`
`{any}`                   | `{1, 'abc', true}`
`{{number}}`              | `{{1, 2, 3}, {10, 11.5, -3}}`
`number or bool`          | `10`, `false`

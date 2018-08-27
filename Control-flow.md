# Control flow
### Content
* [Branching](#branching)
* [Loops](#loops)

## Branching
One-branch if statement
``` eiffel
if condition then
    -- do something
end
```
Two-branch if statement
``` eiffel
if condition then
    -- do something
else
    -- do something 2
end
```
3+ branch if statement
``` eiffel
if condition then
    -- do something
elseif condition2 then
    -- do something 2
else
   -- do something 3
end
```
Multibranch statement
``` eiffel
inspect
    age -- could be a character or integer expression
when 0 then -- could be a character or integer value
    -- action
when 1 then
    -- another action
...
else
    -- default action
end
```
## Loops
TODO

## Classes

Class decloration:
``` eiffel
class
    APPLICATION
end
```

Class constructor (add `create` keyword with feature name)
``` eiffel
class
    APPLICATION
create
    method_name
feature
    method_name(param1: CLASS_NAME; param2: CLASS_NAME)
        do
            -- do something
        end
end
```

## Functions

Command (fuctions with no return parameter) declaration
``` eiffel
feature
    -- some code
    command
        do
            -- do something
        end
end
```
Command with parameters
``` eiffel
feature
    -- some code
    command_with_params(param1: INTEGER; param2: STRING)
        do
            -- do something
        end
end
```

Query (fuctions with no return parameter)
``` eiffel
feature
    -- some code
    query(param1: CLASS1; param2: CLASS2): RETURN_CLASS
        do
            -- do something
            Result := some_variable -- set return result of the function
        end
end
```

This framework utilizes a custom class syntax, used like so:

```lua
class "A"  -- Creates a type definition

class "A" : extends "B" -- creates a type definition with parent class

class "A" {
    ...
}  -- creates a class, with parent class if extends was used before the brackets
```

Classes, when created, have the following rules:

```lua
-- If <class>.__ctr is defined, it's called with all arguments passed to the class
A(1, 2, 3)  -- calls A.__ctr(obj, 1, 2, 3)

-- If a property starts with two underscores, they are added to the metatable of the object
class "B" {
     __tostring = function(self)
        return "Custom tostring"
    end
}
print(tostring(B())) --> Custom tostring
```

When creating classes with more than one function/property, make sure to end each with a comma:

```lua
class "C" {
    p = 1,
    q = 2,
    f = function(self) 
        return 3 
    end,
    r = 4
}
```

To call a function on all parent classes, use `super`:

```lua
class "A" {
    x = function(self)
        return 5
    end
}

class "B" : extends "A" {
    x = function(self)
        return super(self):x() * 2
    end
}

class "C" : extends "B" {
    x = function(self)
        return super(self):x() * 3
    end
}

-- 5 * 2 * 3 = 30
print(C():x()) --> 30
```
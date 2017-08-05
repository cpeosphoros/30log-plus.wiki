## Creating a class

Let us create a `Window` class.

```lua
local class = require "30log"  -- adds 30log to your code
local Window = class("Window") -- creates a class
````

That's it. The string argument _Window_ is the name of the class.
Later on, we can query that name calling `class.name`.

```lua
print(Window.name) -- outputs "Window"
````
Giving a class a name is optional though.

```lua
local unnamedWindow = class()
print(unnamedWindow.name) -- outputs nil
````

We can define attributes for any class.
Let us define a `width` and a `height` attributes for our `Window` class and
assign them values.

```lua
Window.width = 150
Window.height = 100
````

*30log* provides a shortcut, for convenience : passing an optional `params`
table (with named keys) as a second argument to `class()`.

```lua
local Window = class("Window", {width = 150, height = 100})
print(Window.width) -- outputs 150
print(Window.height) -- outputs 100
````

## Named and unnamed classes

When a class has a `name` attribute, it is considered to be a _named class_.
In that case, calling [tostring](http://www.lua.org/manual/5.3/manual.html#pdf-tostring)
or [print](http://www.lua.org/manual/5.3/manual.html#pdf-print) on that class
(or any other function which triggers `__tostring` metamethod) returns a string.
This string specifies the passed-in object is a *class*, gives its *name* and
*memory address*.

```lua
print(Window) -- outputs "class 'Window' (table: 0x0002cdc0)"
````

In case the class has not any named defined, it is considered to be an
_unnamed class_, and this will be reported by a question mark symbol.

```lua
local Window = class(nil, {width = 150, height = 100})
print(Window) -- outputs "class '?' (table: 0x0002cdb8)"
````

This feature is mostly meant for debugging purposes.
Yet, one can define a custom `__tostring` implementation for any class metatable.

```lua
local Window = class('Window')
getmetatable(Window).__tostring = function(t)
  return "I am class "..(t.name)
end
print(Window) -- outputs "I am class Window"
````
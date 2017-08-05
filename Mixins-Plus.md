*30log-plus* provides stronger support for [[Mixins]] than the standard *30log*
library. The goal is avoid code duplication between classes and mixins as much
as possible.

Features included with *30log-plus* are:

* [Chained methods](#chained-methods)
* [Intercepted methods](#intercepted-methods)
* [Setup methods](#setup-methods)

## Chained Methods

Chained methods are methods that, if present in one or more mixin included with
a class, will be executed one after the other, in the order they were included.
If the augmented class also have the same method, it will be executed last,
after all the mixins'.

They are declared in the mixin table as a list with the methods' names, using
the key `chained`.

```
class = require "30log-plus"
mixchain1 = {
	chain = function(self)
		self.a = "C1"
		self.b = "C1"
		return true
	end,
	chained = {"chain"}
}
mixchain2 = {
	chain  = function(self)
		self.a = "C2"
		self.c = "C2"
		return true
	end,
	chained = {"chain"}
}
aclass       = class()
aclass.chain = function(self)
	self.a = "AA"
	return true
end
bclass = aclass:extend():with(mixchain1):with(mixchain2)
inst = bclass()
print(inst.a, inst.b, inst.c)
--> "AA", "C1", "C2"
```

If a mixin's chained method returns false or nil, the chain will be interrupted
at that point.
```
mixchain2 = {
	chain  = function(self)
		self.a = "C2"
		self.c = "C2"
		return false
	end,
	chained = {"chain"}
}
bclass = aclass:extend():with(mixchain1):with(mixchain2)
inst = bclass()
print(inst.a, inst.b, inst.c)
--> "C2", "C1", "C2"
```

## Intercepted Methods

To be implemented

## Setup methods

As with classes, mixins may implement a `:setup(...)` method which will be
called on instantiation, but with `self` referring to the class object, not the
instance being created, before `:init(...)` is called on the new instance.

The parameters of `:setup(...)` will be the same passed to ":new(...)".

Mixins' setup methods will be ran in the order they were included, *after* the
class's and its super classes' setup methods, if any.
# Member Expressions

Member expressions take two main forms depending on the operator:

* `foo.bar` generates methods `foo:__get_bar()` or `foo:__set_bar(...)` depending on context
* `foo['bar']` generates `foo:__getindex('bar')` or `foo:__setindex('bar',...)` depending on context

However, to facilitate binding to vanilla Lua libraries, the following are also provided:

* `foo::bar` generates `foo.bar`
* `foo::['bar']` generates `foo['bar']`

# Method Calls

Method calls compile to their Lua equivalent `:` call. So `foo.bar(42)` becomes `foo:bar(42)`. However, for each method defined, a getter is generated which returns a closure capturing the `self` reference:

```
class Foo {
  greet() {
    print("Hello I'm a %{self}")
  }
}
let foo = new Foo()
let greet = foo.greet // tear off a closure via foo:__get_greet()
greet()               // Hello I'm a Point
```

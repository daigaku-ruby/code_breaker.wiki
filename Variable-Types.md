## Examples

Constants:
```ruby
CodeBreaker.parse("Object")
# => { const: :Object }
```

Instance variables:
```ruby
CodeBreaker.parse("@title")
# => { ivar: :@title }
```

Class variables:
```ruby
CodeBreaker.parse("@@size")
# => { cvar: :@@size }
```

Global variables:
```ruby
CodeBreaker.parse("$redis")
# => { gvar: :$redis }
```

Local variables:
```ruby
CodeBreaker.parse("count = 4; count")
# => [{:lvasgn=>[:count, Fixnum]}, {:lvar=>:count}]
```
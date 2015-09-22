## Examples

Including ranges:
```ruby
CodeBreaker.parse("'a'..'Z'")
# => {:irange=>[String, String]}

CodeBreaker.parse("1.2..'impossible range, still parsed'")
{:irange=>[Float, String]}
```

Excluding ranges:
```ruby
CodeBreaker.parse("1.2...4")
# => {:erange=>[Float, Fixnum]} 
```
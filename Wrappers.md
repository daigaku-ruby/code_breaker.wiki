## Examples

Braces are parsed as additional nested Arrays:

```ruby
CodeBreaker.parse("1 + 3.5 * Rational(2,3) - Complex(1, 2)")
# => [Fixnum, :+, Float, :*, Rational, :-, Complex] 

CodeBreaker.parse("((1 + 3.5) - Rational(2,3)) * Complex(1, 2)")
# => [[[Fixnum, :+, Float], :-, Rational], :*, Complex] 
```

Empty strings and comments are parsed as an empty Array:

```ruby
CodeBreaker.parse('')
CodeBreaker.parse('# a comment')
# => []
``` 

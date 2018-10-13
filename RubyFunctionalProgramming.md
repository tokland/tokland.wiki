# The theory #

From the [Wikipedia](http://en.wikipedia.org/wiki/Functional_programming): "Functional programming is a programming paradigm that treats computation as the evaluation of mathematical functions and avoids state and mutable data". In other words, functional programming promotes code with no side effects, no change of value in variables. It opposes to imperative programming, which emphasizes change of state.

So, what are the advantages?

  * Cleaner code: "variables" are not modified once defined, so we don't have to follow the change of state to comprehend what a function, a, method, a class, a whole project works.

  * Referential transparency: Expressions can be replaced by its values. If we call a function with the same parameters, we know for sure the output will be the same (there is no state anywhere that would change it). There is a reason for which Einstein defined _insanity_ as "doing the same thing over and over again and expecting different results".

Referential transparency opens the gate to some nice things:

  * Parallelization: If calls to functions are independent, they may be executed in different processes or even machines with no race-condition issues. All the nasty details of "normal" concurrency code (locks, semaphores, ...) just vanish on the functional paradigm.

  * Memoization. Since a function call is equivalent to its return value, we may be cache them.

  * Modularization: We have no state that pervades the whole code, so we build our project with small, black boxes that we tie together, so it promotes bottom-up programming.

  * Ease of debugging: Functions are isolated, they only depend on their input and their output, so they are very easy to debug.

# Functional programming in Ruby #

Can we apply it to our daily-programming in Ruby (which is, indeed, not a functional language)? FP is, in its general sense, a programming style, it may be used in any language. Of course it will be the more natural way on languages specially designed for the paradigm, but to some extend, it can be applied to any language.

This guide does not pretend to promote bizarre code just to adhere to theoretical functional purity. On the contrary, **use FP whenever it increases the quality of code**.

## Don't update variables, create new ones ##

### Don't append to arrays or strings ###

No:

```ruby
indexes = [1, 2, 3]
indexes << 4
indexes # [1, 2, 3, 4]
```

Yes:

```ruby
indexes = [1, 2, 3]
all_indexes = indexes + [4] # [1, 2, 3, 4]
```

### Don't update hashes ###

No:

```ruby
hash = {:a => 1, :b => 2}
hash[:c] = 3
hash
```

Yes:

```ruby
hash = {:a => 1, :b => 2}
new_hash = hash.merge(:c => 3) 
```

### Don't use bang methods which modify in-place ###

No:

```ruby
string = "hello"
string.gsub!(/l/, 'z')
string # "hezzo"
```

Yes:

```ruby
string = "hello"
new_string =  string.gsub(/l/, 'z') # "hezzo"
```

### How to accumulate values ###

No:

```ruby
output = []
output << 1
output << 2 if i_have_to_add_two
output << 3
```

Yes:

```ruby
output = [
  1,
  (2 if i_have_to_add_two),
  3,
].compact
```

## Don't reuse variables ##

That's a common pattern we should avoid:

```ruby
number = gets
number = number.to_i
```

While here we're not updating `number` but overriding the old variable, if updating variables is bad (from a FP perspective), so is overriding them. The principle is the same: once you write `number = gets`, `number` should have the same value for all the scope. If you want to apply some transformation, just use different names:

```ruby
number_string = gets
number = number_string.to_i
```

Remember, as in math, `somevar = value`, should be a contract between the writer and the future reader: every time `somevar` is found in the scope, you can substitute it by `value`.

## Blocks as higher-order functions ##

If a language is to be used functionally we need higher-order functions. That's it, functions can take other functions as parameters, and can also return other functions.

Ruby (along with Smalltalk and some others) is special in this regard, the facility is built-in in the language: **blocks**. A block is an anonymous piece of code you can pass around and execute at will. Let's see a typical usage of blocks to build functional constructions.

### init-empty + each + push = map ###

No:

```ruby
dogs = []
["milu", "rantanplan"].each do |name|
  dogs << name.upcase
end
dogs # => ["MILU", "RANTANPLAN"]
```

Yes:

```ruby
dogs = ["milu", "rantanplan"].map do |name|
  name.upcase
end # => ["MILU", "RANTANPLAN"]
```

### init-empty + each + conditional push -> select/reject ###

No:

```ruby
dogs = []
["milu", "rantanplan"].each do |name|
  if name.size == 4
    dogs << name
  end
end
dogs # => ["milu"]
```

Yes:

```ruby
dogs = ["milu", "rantanplan"].select do |name|
  name.size == 4
end # => ["milu"]
```

### initialize + each + accumulate -> inject ###

No:

```ruby
length = 0
["milu", "rantanplan"].each do |dog_name|
  length += dog_name.length
end
length # => 14
```

Yes:

```ruby
length = ["milu", "rantanplan"].inject(0) do |accumulator, dog_name|
  accumulator + dog_name.length
end # => 14
```

In this particular case, when there is a simple operation between accumulator and element, we don't need to write the block, just pass the symbol of the binary operation and the initial value:

```ruby
length = ["milu", "rantanplan"].map(&:length).inject(0, :+) # 14
```

### empty + each + accumulate + push -> scan ###

Imagine you don't want only the final result of a fold (the inject we saw before) but also the partial values. In imperative style, you'd write:

```ruby
lengths = [0]
total_length = 0
["milu", "rantanplan"].each do |dog_name|
  total_length += dog_name.length
  lengths << total_length
end
lengths # [0, 4, 14]
```

In the functional world, Haskell calls it [scan](http://zvon.org/other/haskell/Outputprelude/scanl_f.html), C++ calls it [partial\_sum](http://www.cplusplus.com/reference/std/numeric/partial_sum/), Clojure calls it [reductions](http://clojuredocs.org/clojure_core/clojure.core/reductions). Ruby has no such function, so let's write our own:

```ruby
lengths = ["milu", "rantanplan"].partial_inject(0) do |acc, dog_name|
  acc + dog_name.length
end # [0, 4, 14]
```

`Enumerable#partial_inject` can be written:

```ruby
module Enumerable
  def partial_inject(initial_value, &block)
    inject([initial_value, [initial_value]]) do |(accumulated, output), element|
      new_value = yield(accumulated, element)
      [new_value, output << new_value]
    end[1]
  end
end
```

### initial assign + conditional assign + conditional assign + ... ###

We see code like this all the time:

```ruby
name = obj1.name
name = obj2.name if !name
name = ask_name if !name
```

At this point, you should feel uneasy with code like this. A variable has now this value, now this other one, the variable name is being repeated everywhere. A functional approach is shorter and clearer:

```ruby
name = obj1.name || obj2.name || ask_name
```

Another example with more complex conditions:

```ruby
def get_best_object(obj1, obj2, obj3)
  return obj1 if obj1.price < 20
  return obj2 if obj2.quality > 3
  obj3
end
```

We are making the code harder to read just to save some lines. Don't do that. This can be written as a more clear expression like this:

```ruby
def get_best_object(obj1, obj2, obj3)
  if obj1.price < 20
    obj1
  elsif obj2.quality > 3
    obj2
  else
    obj3
  end
end
```

A bit more verbose, but the logic (now indented) is much more clear than a bunch of in-line if/unless. As a rule of thumb, use inline conditionals only and only if you are doing a real side-effect, not variable assignations nor returns:

```ruby
country = Country.find(1)
country.invade if country.has_oil?
# more code here
```
### How to create a hash from an enumerable ###

## OOP and functional programming ##

Joe Armstrong (the creator of Erlang) discussed in "Coders At work" about the reusability of Object-Oriented Programming:

"I think the lack of reusability comes in object-oriented languages, not in functional languages. Because the problem with object-oriented languages is they've got all this implicit environment that they carry around with them. You wanted a banana but what you got was a gorilla holding the banana and the entire jungle."

To be fair, in my opinion, it's not an intrinsic problem of OOP. You can write OOP code which is also functional, but certainly:

  * Typical OOP tends to emphasize change of state in objects.
  * Typical OOP tends to impose tight coupling between layers (which hinders modularization).
  * Typical OOP mixes the concepts of identity and state.
  * Mixture of data and code raises both conceptual and practical problems.

Rich Hickey, the creator of Clojure (a functional Lisp-dialect for the JVM), discusses state, values, and identity in this [excellent talk](http://www.infoq.com/presentations/Value-Identity-State-Rich-Hickey).

## Everything is an expression ##

You may write this:

```ruby
if found_dog == our_dog 
  name = found_dog.name
  message = "We found our dog #{name}!"
else
  message = "No luck"
end
```

However, control-structures (`if`, `while`, `case` and so on) also return an expression, so let's just write:

```ruby
message = if found_dog == my_dog
  name = found_dog.name
  "We found our dog #{name}!"
else
  "No luck"
end
```

It's not only that we don't repeat the variable name `message`, also the intent is much more clear: while there is a bunch of code which may be large (and using a lot of other variables we don't really care about), we can concentrate on what it does (return a message). Again, we are narrowing down the scope of our code.

Another advantage, FP code, being expressions, can be used to build data:

```ruby
{
  :name => "M.Cassatt",
  :paintings => paintings.select { |p| p.author == "M.Cassatt" },
  :birth => painters.detect { |p| p.name == "M.Cassatt" }.birth.year,
}
```

## Recursion ##

Pure functional languages, having no implicit state, use recursion a lot. To avoid infinite stacks, functional languages have a mechanism called tail-recursion optimization (TCO). Ruby 1.9 has this mechanism coded but it's disabled by default, so you don't use it if you expect your code to work everywhere.

However, in certain circumstances, recursion is still valid and usable, even if a new stack is created on each recursion. Note that some usages of recursion may be achieved with folds (like `Enumerable#inject`).

To enable TCO in MRI-1.9:

```ruby
RubyVM::InstructionSequence.compile_option = {
  :tailcall_optimization => true,
  :trace_instruction => false,
}
```

Simple example:

```ruby
module Math
  def self.factorial_tco(n, acc=1)
    n < 1 ? acc : factorial_tco(n-1, n*acc)
  end
end
```

You still can use it when the recursion-depth is very unlikely to be large:

```ruby
class Node
  has_many :children, :class_name => "Node"

  def all_children
    self.children.flat_map do |child|
      [child] + child.all_children
    end
  end
end
```

## Lazy enumerators ##

_Lazy evaluation_ delays the evaluation of the expression until it's needed, as opposed to _eager evaluation_, where expressions are calculated when a variable is assigned, a function called, etc, even if it's not really used anywhere. Laziness is not a requisite for FP, but it's a strategy that fits nicely on the paradigm (Haskell is probably the best example, laziness pervades the language).

Ruby uses, basically, eager evaluation (though as in many other languages, it does not evaluate expressions on conditionals if not reached, it short-circuits boolean operators &&, ||, etc). However, as any language with high-order function, delayed evaluation is supported implicitly because the programmer decides when blocks are going to be called.

Also, enumerators are available from Ruby 1.9 (use _backports_ for 1.8) and they provide a clean interface for defining lazy enumerables. The classical example is to build a numerator that returns _all_ the natural numbers:

```ruby
require 'backports' # needed only for 1.8
natural_numbers = Enumerator.new do |yielder|
  number = 1
  loop do
    yielder.yield number
    number += 1
  end
end
```

Which could be re-written in a more functional spirit:

```ruby
natural_numbers = Enumerator.new do |yielder|
  (1..1.0/0).each do |number|
    yielder.yield number
  end
end
```

```ruby
natural_numbers.take(10)
# [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
```

Now, try to do a `map` on `natural_numbers`, what happens? it never ends. Standard enumerable methods (map, select, etc) return an array so they won't work if the input is an infinite stream. Let's extend the `Enumerator` class, for example with this lazy `Enumerator#map`:

```ruby
class Enumerator
  def map(&block)
    Enumerator.new do |yielder|
      self.each do |value|
        yielder.yield(block.call(value))
      end
    end
  end
end
```

And now we can do a map on our stream of all natural numbers:

```ruby
natural_numbers.map { |x| 2*x }.take(10)
# [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

Enumerators are great as building blocks of lazy behaviors, but you can use libraries that implement all the enumerable methods in a lazy fashion:

https://github.com/yhara/enumerable-lazy

```ruby
require 'enumerable/lazy'
(1..1.0/0).lazy.map { |x| 2*x }.take(10).to_a
# [2, 4, 6, 8, 10, 12, 14, 16, 18, 20]
```

### Advantages of lazy evaluation ###

1. The obvious: you don't build and store complete structures if you don't need to (which may be efficient in CPU, memory, or both).

2. Not so obvious: Lazy evaluation makes possible to write code that does not know (not want to know) more than it needs to. Let's see an example: you wrote a solver of some kind that yields an infinite number of solutions, but at some point, you only want to get the first 10. You'd write something like:

```ruby
solver(input, :max => 10) 
```

When you are working with lazy structures there is no need to say when to stop. The caller decides how many values it wants. The code becomes simpler:

```ruby
solver(input).take(10)
```

## A practical example ##

Exercise: "What's the sum of the first 10 natural number whose square value is divisible by 5?".

```ruby
Integer::natural.select { |x| x**2 % 5 == 0 }.take(10).inject(:+) #=> 275
```

Let's compare it with the equivalent imperative version:

```ruby
n, num_elements, sum = 1, 0, 0
while num_elements < 10
  if n**2 % 5 == 0
    sum += n
    num_elements += 1
  end
  n += 1
end
sum #=> 275
```

I hope this example shows some of the advantages we discussed in this document:

  1. Compactness: You'll write less code. Functional code deals with expressions, and expressions are chainable; imperative code deals with variable modifications (statements), which are not chainable.

> 2. Abstraction: You can argue that we are hiding a lot of code when using `select`, `inject`, ...), and so on, and I am glad you brought it up because that's exactly what we are doing. Hiding generic, reusable code, that's what all programming -but specially functional programming- is about, about writing abstractions. We are not happy because we write fewer lines of code, we are happy because we reduced the complexity of our code by identifying reusable patterns.

> 3. More declarative: Look at the imperative version, it's an amorph bunch of code that at first glance -not being commented- you have absolutely no idea what it may be doing. You may say: 'well, let's start here, jot down the values for `n` and `sum`, do some loops, see how they evolve, look at the last iteration' and so on. The functional version, on the other hand, is self-explanatory, it describes, it declares what it's doing, not how it's doing it.

"Functional programming is like describing your problem to a mathematician. Imperative programming is like giving instructions to an idiot" (arcus, #scheme on Freenode).

# Conclusion #

A better understanding of the principles of Functional Programming will help us to write more clear, reusable and compact code. While Ruby is basically an imperative language, it also has great functional capabilities; know when and how to use them (and when not to). "state is the root of all evil", avoid global mutable state whenever possible.

# Presentations #

  * Workshop at [Conferencia Rails 2011](http://conferenciarails.org/): [Functional Programming with Ruby](http://public.arnau-sanchez.com/ruby-functional/) ([slideshare](http://www.slideshare.net/tokland/functional-programming-with-ruby-9975242))

# Translations of this article #

  * [Chinese](https://github.com/JuanitoFatas/Ruby-Functional-Programming) (by Juanito Fatas)

  * [Japanese](http://www.h6.dion.ne.jp/~machan/misc/FPwithRuby.html) (by takomachan)

# Further reading #

http://en.wikipedia.org/wiki/Functional_programming

http://www.defmacro.org/ramblings/fp.html

http://www.cse.chalmers.se/~rjmh/Papers/whyfp.html

http://www.khelll.com/blog/ruby/ruby-and-functional-programming/

http://www.bestechvideos.com/2008/11/30/rubyconf-2008-better-ruby-through-functional-programming

http://channel9.msdn.com/Blogs/pdc2008/TL11

http://www.infoq.com/presentations/Value-Identity-State-Rich-Hickey
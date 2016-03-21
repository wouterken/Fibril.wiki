
Guards also provide the means of iterating over Fibrils. A Fibril can be a nice way to express a single unit of computation. You may wish to execute this unit of computation multiple times. Guards can optionally be fed a depletion condition or counter causing them to execute their corresponding fibril repeatedly until the guard is depleted.
E.g


```ruby
Fibril do
  fibril(:output_loop){
    puts "Hello there:"
    puts "Your response: #{variables.user_input}" if variables.user_input
  }.until{ variables.user_input == 'bye' }

  fibril(:input_loop){
    variables.user_input = gets.strip
  }.while{ variables.user_input != 'bye' }

  await(:output_loop){
    puts "Goodbye"
  }
end
```

Depletion conditions can take the following forms"

```ruby
fibril{ ... }.until{ truthy/falsy }
fibril{ ... }.while{ truthy/falsy }
fibril{ ... }.loop( n )
```

Next: [Looping Fibrils](https://github.com/wouterken/Fibril/wiki/Looping-Fibrils)

Previous: [Awaiting Guards](https://github.com/wouterken/Fibril/wiki/Awaiting-Guards)
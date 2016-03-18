Starting a Fibril is similar to starting a thread or Fiber in Ruby. You create a new instance while passing a block to represent the code you wish to run inside the fibril.

Note that Fibrils can be started inside other Fibrils.

The key difference is that code inside a Fibril processes inside an event loop, similar to what you see in JavaScript. Unlike in JavaScript where the Event Loop is simply a part of the runtime which you cannot control, in Fibril you can start and stop the event loop as needed which will allow you to use Fibrils only where needed inside plain old ruby code.

To start an event loop simply construct an outer fibril.


```ruby
Fibril do
  puts "I'm inside the event loop!"
end

# or

fibril{
  puts "I'm inside the event loop!"
}
```

The code above will print the statement after which the event loop will instantly terminate. In Fibril the event loop is smart enough to start and stop as needed. If there are no jobs or outstanding events to process it will terminate.

To see the benefits of using Fibril you will likely want to start two or more Fibrils inside the event loop.

Read the next sections to discover various examples of how you might do this.

Previous: [Home](https://github.com/wouterken/Fibril/wiki)
Previous: [Yielding from a Fibril](https://github.com/wouterken/Fibril/wiki/Yielding-From-a-Fibril)
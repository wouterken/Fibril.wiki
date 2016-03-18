Alternatively you can use futures to encapsulate asynchronous sections of your code. A future is essentially just a thin wrapper around a thread, that can be awaited inside a Fibril.
Once you call await on a future the Fibril will not resume until the future has completed its execution.


```ruby
Fibril do # Start the event loop

  fibril{
    io = future{
      data     = read_data()
      response = post_data(data)
    }
    response = await(io)
    puts "Response is #{response}"
  }

  fibril{ # Short task
    puts "\nStarting short task"
    puts "Finishing short task"
  }
end

```

Next: [Guards](https://github.com/wouterken/Fibril/wiki/Guards)


Previous: [Async Helper](https://github.com/wouterken/Fibril/wiki/Async-Helper)
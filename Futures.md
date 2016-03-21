Alternatively you can use futures to encapsulate asynchronous sections of your code. A future is essentially just a thin wrapper around thread, that can be awaited inside a Fibril.
Once you call await on a future the Fibril will not resume until the future has completed its execution.

Futures can be a useful way to group asynchronous code together and can be awaited inside Fibrils other than the one that created the future.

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

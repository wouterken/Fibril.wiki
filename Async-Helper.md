```ruby
fibril{ # Start the event loop

  fibril{
    data     = read_data()
    response = post_data(data)
    puts "Response is #{response}"
  }

  fibril{ # Short task
    puts "\nStarting short task"
    puts "Finishing short task"
  }
}

```
In the above example we suppose that read_data and post_data are both IO functions that take an indeterminate amount of time. The top fibril will therefore also block for an indeterminate amount of time before it finishes and the short task starts.

Instead we could write it like this:


```ruby
Fibril do # Start the event loop

  fibril{
    data     = async.read_data()
    response = async.post_data(data)
    puts "Response is #{response}"
  }

  fibril{ # Short task
    puts "\nStarting short task"
    puts "Finishing short task"
  }
end

```
In this example the upper fibril will allow the event loop to continue processing other tasks while it waits for the async operations to complete. Once the IO has completed the top fibril will continue to execute in an identical way to the Fibril in the previous example.

Fibril adds the `async` helper to the BasicObject, allowing any method at all to be executed asynchronously inside a Fibril. No need to write special async versions of methods yourself.


Next: [Futures](https://github.com/wouterken/Fibril/wiki/Futures)

Previous: [Asynchronous code in a Fibril](https://github.com/wouterken/Fibril/wiki/Asynchronous-Code-in-a-Fibril)

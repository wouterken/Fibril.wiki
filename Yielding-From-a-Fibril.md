The safest way to use a Fibril is to not use any asynchronous code at all. While doing this will definitely not yield you any performance benefits it is still tremendously useful to allow you to process multiple tasks concurrently in a cooperative manner. This is handy in scenarios where some short lived task is blocked from executing due to a long running task which is still running. Without some means of concurrency the short lived task will simply have to wait for the long running task to finish.

With Fibril you can execute both of these tasks concurrently while still remaining on a single thread. The only requirement is that you yield at strategic intervals inside the larger task to allow short lived tasks to complete. The `tick` keyword in Fibril allows you to do exactly this.
(You need to use `Fibril.current.tick` if you are not calling this directly from within the block of the running fibril)

```ruby

Fibril do # Start the event loop

  fibril{ # Long task
    puts "Starting long task"
    10.times do |i|
      print "#{i},"
      sleep 0.05
    end
    puts "\nFinishing long task"
  }

  fibril{ # Short task
    puts "\nStarting short task"
    puts "Finishing short task"
  }
end
```

In the above example the long task doesn't ever give the short task a chance to process. It occupies the event loop until the fibril has completed.
To allow the short task to overtake the long task we need to be a little more gracious.
E.g

```ruby
Fibril do # Start the event loop

  fibril{ # Long task
    puts "Starting long task"
    10.times do |i|
      print "#{i},"
      tick
      sleep 0.05
    end
    puts "\nFinishing long task"
  }

  fibril{ # Short task
    puts "\nStarting short task"
    puts "Finishing short task"
  }
end

```

In this example the long running tasks allows the event loop to tick at various logical stages throughout its execution. Upon a tick the event loop will resume the next task in the queue and the remainder of the current task will be added to the end of the queue. The same work is done, but the short task is given the opportunity to finish first.

Next: [Smart Fibril iteration using the Tick helper](https://github.com/wouterken/Fibril/wiki/Smart-Fibril-iteration-using-the-Tick-Helper)

Previous: [Starting a Fibril](https://github.com/wouterken/Fibril/wiki/Starting-a-Fibril)

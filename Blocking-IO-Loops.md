Fibril can be very useful when interacting with any other libraries where it is common to launch a blocking IO loop to handle IO events. While Fibril will not provide any advantages over running just one of these, Fibril will provide you with the means to have more than one of these working together. An easy way to do this is to write your own subclass of the `NonBlockingIOWrapper` class.

For an example we can imagine we are hoping to subscribe to a Redis channel, but need to be able to respond to other tasks in the event loop simultaneously. We can create a subclass of `NonBlockingIOWrapper` to capture all messages on a redis channel. The `NonBlockingIOWrapper` is simply another thin abstraction around a thread, where results from the asynchronous message can be queued and fed to any awaiting Fibrils. This means that while the listening for messages is happening asynchronously the consuming of messages can still be handled by a safely and synchronously inside the main thread.

```ruby
require 'redis'

class RedisPubSubWrapper < Fibril::NonBlockingIOWrapper
  attr_accessor :pub, :sub, :channel_name

  def initialize(channel_name)
    self.channel_name = channel_name
    self.pub, self.sub = Redis.new, Redis.new
    super{ sub.subscribe(channel_name){|on| on.message(&receive) }}
  end

  def publish(msg)
    pub.publish(channel_name, msg)
  end
end
```

The wrapper described above allows us to publish and subscribe to a given named redis channel.
The block passed to super in the constructor is executed in it's own thread. Code inside this block
can call 'receive' to send incoming messages back to any awaiting Fibrils. Now we can easily publish and subscribe to one or more Redis channels inside Fibril code.

E.g

```ruby
redis = RedisPubSubWrapper.new 'test'
fibril{
  incoming = await(redis)
  puts "Got #{incoming} from Redis!"
}.loop(3)
```

The above code will listen to the redis channel test, and print the first 3 messages published to that channel.

```ruby

def publish(redis)
  puts "What would you like to publish: ?"
  redis.publish(gets)
end

def recv(redis)
  _channel, message = redis.await
  puts "RECV: #{message}"
end

Fibril do
  redis = RedisPubSubWrapper.new 'test'
  fibril.publish(redis).loop(3, 0.1)
  fibril.recv(redis).loop(3)
  fibril.recv(redis).loop(3)
end

```

The code in this example is a little more complex. Here we :

* Again create a Redis IO Wrapper which is subscribed to the test channel.
* We then create and launch a fibril (using the #fibril proxy) that executes the 'publish' method defined above. (Because we aren't using blocks to create our fibril here we need to pass the required redis instance along as a parameter).
* We tell this fibril to execute 3 times, and wait at least 0.1 seconds between iterations
* We also create a fibril around the recv method and just like the above also need to pass in the required IO wrapper instance as an argument. This fibril is also told to execute 3 times.
* Then 3 times, the following happens:
  * The publish fibril, gets user input and publishes it using our IO wrapper.
  * The recv fibril, receives the published message and puts it to our console.
* The EventLoop has no more queued tasks and exits.


Next: [Concurrent iteration inside a Fibril](https://github.com/wouterken/Fibril/wiki/Concurrent-iteration-inside-a-Fibril)

Previous: [Looping Fibrils](https://github.com/wouterken/Fibril/wiki/Looping-Fibrils)

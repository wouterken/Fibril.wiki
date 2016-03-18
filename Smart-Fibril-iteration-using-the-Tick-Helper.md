Manually inserting tick statements can often feel overly [] as often in a busy algorithm it makes sense to simply tick at the start or at the end of each step in some iteration. Fibril provides the tick helper to help these kinds of algorithms run concurrently.

```ruby
Fibril do
  [*0...10].tick.each do |i|
    puts "Do something with #{i}"
  end

  [*10...20].tick.each do |i|
    puts "Do something with #{i}"
  end
end
```
By default there will be a tick inserted at the beginning of each iteration. The tick helper takes the optional named boolean arguments `tick_before` and `tick_after` to allow you to specify when you would like the loop to tick.

These two loops will automatically interleave their execution. You can interleave more complex types of iteration such as mapping and filtering. See the [Guards](https://github.com/wouterken/Fibril/wiki/Guards) section for more information about this.

Previous: [Yielding From a Fibril](https://github.com/wouterken/Fibril/wiki/Yielding-from-a-Fibril)

Next: [Asynchronous code in a Fibril](https://github.com/wouterken/Fibril/wiki/Asynchronous-Code-in-a-Fibril)
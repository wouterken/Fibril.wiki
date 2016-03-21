
Any time you create a Fibril inside the event loop the return value is a guard. This guard represents the execution of the newly created Fibril and can be awaited. Once the corresponding fibril has completed the awaiting code is resumed.

A single guard can be awaited in more than one place. In this case the awaiting fibrils are resumed in the same order that they awaited the guard.

More than one guard can be awaited at once, and the awaiting code will not resume until all awaited guards have been depleted.


In the following example we construct a guard representing a Fibril that makes an async HTTP request and await the result of this request inside a second Fibril

```ruby

Fibril do
  http_guard = fibril{
    async.getHTTP('http://google.com')
  }

  fibril{
    puts "Do some stuff"
    result_of_http_request = await(http_guard)
    puts "Got #{result_of_http_request}"
  }
end
```

As you can see in this case the order of defining these Fibrils matters and the second fibril refers to a variable inside its outer scope. It may not always be possible to refer to guard variables directly as they may have either.
* A. Been defined elsewhere
* B. Not yet been defined.
In these cases you can refer to the guards by name.
When you construct a fibril you can optionally pass in a symbol to name the corresponding guard.

In this fashion you can already express a dependency on a guard (Also by name) before it has been defined.

In the example below we will create a Fibril with a depedency on a guard before we have defined the guard itself.

(Also note the use of the use of the blockless 'fibril' helper to execute a delegate method within a fibril)

```
E.g

def get_http_results
  puts "Do some stuff"
  result_of_http_request = await(:http_guard)
  puts "Got #{result_of_http_request}"
end

Fibril do
  fibril.get_http_results
  fibril(:http_guard){
    async.getHTTP('http://google.com')
  }
end
```

Next: [Awaiting Guards](https://github.com/wouterken/Fibril/wiki/Awaiting-Guards)

Previous: [Guards](https://github.com/wouterken/Fibril/wiki/Guards)
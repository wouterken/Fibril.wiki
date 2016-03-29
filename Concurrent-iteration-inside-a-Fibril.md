In certain cases you may wish to process many items in a list concurrently. Processing each item synchronously is too slow, but similarly starting a new thread for every single item can starve resources. Fibril allows you to iterate through a collection and perform processing with in-built pooling helpers. This way you can execute items in a list concurrently but limit the number of items that can be processing at once. 

For example you may want to iterate through a collection URLs and gather a response for each URL. You might decide to process up to 4 URLs simultaneously. 

```ruby
urls.each.n_fibrils(4) do |url|
  result = async.getHTTP(url)
  ...
end
```

The above code will allow up to 4 fibrils to be executing at once, and continue processing each item in the list until none remain.

Similar to other iteration helpers, a name can be passed to the n_fibrils call to create a named guard.
E.g

```ruby
Fibril do
  [1,2,3,4,5,6,7,8].each.with_index.n_fibrils(:n_fibrils, 4) do |elm, i|
    puts "Start: #{elm}"
    async.sleep ((4 - (i % 4)) / 2)./(100.0)
    puts "Finish: #{elm}"
  end


  await(:n_fibrils){
    puts "Concurrent iteration finished!"
  }
end
```
Next: []()

Previous: [Blocking IO Loops](https://github.com/wouterken/Fibril/wiki/Blocking-IO-Loops)

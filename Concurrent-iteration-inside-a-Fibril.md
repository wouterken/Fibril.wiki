In certain cases you may wish to process many items in a list concurrently. Processing each item synchronously is too slow, but similarly starting a new thread for every single item can starve resources. Fibril allows you to iterate through a collection and perform processing with in-built pooling helpers. This way you can execute items in a list concurrently but limit the number of items that can be processing at once. 

```ruby
```

Next: []()

Previous: [Blocking IO Loops](https://github.com/wouterken/Fibril/wiki/Blocking-IO-Loops)

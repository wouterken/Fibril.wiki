The Fibril `await` method takes two forms which are _NOT_ equivalent.

1. `result_one, result_two = await(:guard_one, :guard_two)`
2. `await(:guard_one, :guard_two) do |result_one, result_two| ...`

Form 1. will block the surrounding fibril until the guard dependencies have been met. It will then return the results of the dependent fibrils and continue execution

Form 2. will not block the surrounding fibril but will execute the given block when all guard dependencies have been met

Next: [Iteration & Enumerables](https://github.com/wouterken/Fibril/wiki/Iteration-and-Enumerables)

Previous: [Creating Guards](https://github.com/wouterken/Fibril/wiki/Creating-Guards)

Guards

Using guards is the best way to ensure code between multiple fibrils stays in sync.
You can use Guards to:
  * Only start one fibril when one or more prerequisite fibrils have finished
  * Pause execution of a fibril until one or more prerequisite fibrils have finished
  * Read the return value of one or more other fibrils
  * Read the return value of enumerable methods using fibrils

The execution order of synchronous Fibrils is deterministic, however once there is asynchronism in the mix this guarantee is thrown out the window. Guards can serve as a simple means to ensure your code is in a known, expected state before continuing onwards after some asynchronous code has completed.


Next: [Creating Guards](https://github.com/wouterken/Fibril/wiki/Creating-Guards)

Previous: [Futures](https://github.com/wouterken/Fibril/wiki/Futures)

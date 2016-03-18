Sometimes you will reach a point where the execution needs to wait on factors outside of your code before it can complete. A good example of this is network communication, or waiting for user input.

In this example it is very wasteful to block the single threaded code while waiting as this prevents any other code from executing in the meantime. 

In this case it makes a lot of sense to execute this blocking code in a separate thread. Once the blocking operation is complete it can then add itself back to the event loop to resume its execution. 

The beauty of this is that asynchronous operations yield to allow other code to continue executing, but the executing fibril will resume once the asynchronous operation is completed. The advantage of using Fibrils for this is that all code except for the single blocking operation is still executed in a single thread, and the code you write looks linear. No need for callback functions or blocks.


Previous: [Smart Fibril iteration using the Tick Helper](https://github.com/wouterken/Fibril/wiki/Smart-Fibril-iteration-using-the-Tick-Helper)

Next: [Async Helper](https://github.com/wouterken/Fibril/wiki/Async-Helper)
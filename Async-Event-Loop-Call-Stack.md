## Async
- Functions that are removed from the call stack and sent to the WebAPI to complete
- Upon completion they are sent to the task queue
- Upon clear call stack they are sent to the call stack to perform their callback

## Event Loop
- A system that checks the task queue for queued tasks
- then checks the call stack for emptiness
- then pushes the first queued task to the call stack

## Call Stack
- A list of function calls
- Once a function call is complete, it is removed from the call stack
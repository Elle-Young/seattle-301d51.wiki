# Last In, First Out

The final function called, will be the final function added to the call stack. Once executed (or attended to), the call is removed from the stack. 

'Manage function invocation (call): The call stack maintains a record of the position of each stack frame. It knows the next function to be executed (and will remove it after execution). This is what makes code execution in JavaScript synchronous.

Think of yourself standing on a queue, in a grocery store cash point. You can only be attended to after the person in front of you have been attended to. That’s synchronous.

This is what we mean by “manage function invocation”.'



## This code block represents a satisfied call stack with no errors. 

```
function firstFunction(){ 
console.log("Hello from firstFunction");
}

function secondFunction(){ f
irstFunction(); console.log("The end from secondFunction");
}

secondFunction();
```
## This code block causes stack overflow.
```
function callMyself(){  callMyself();}callMyself();
```
# SOURCES

<https://codeburst.io/javascript-error-messages-debugging-d23f84f0ae7c> *ERROR REFERENCES AND DEBUGGING

<https://www.freecodecamp.org/news/understanding-the-javascript-call-stack-861e41ae61d4/> *GREAT CALLSTACK REFERENCE
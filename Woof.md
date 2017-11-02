Doing some digging on Bulldog because some changes might be needed. Finally took a hard look at woof to see what it is and why it's needed.

So woof.js gets called first and creates a window.WOOF object (right word?) with two functions exported: `register` and `init`.

Then woof.mod.*.js get called and all those functions are "registered".

Then woof.init.js "calls" them with `[.call()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Function/call)`


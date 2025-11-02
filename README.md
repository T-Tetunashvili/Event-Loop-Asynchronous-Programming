### Event Loop & Asynchronous Programming - This is critical. You need to understand how Node's single-threaded, non-blocking architecture works, callbacks, promises, and async/await patterns. This is what makes Node.js different from other backend technologies.

### Asynchronous Programming in javascript

**How promises work**

<hr/>

```
const data = new Promise((resolve, reject) => {
   const randomNum = Math.floor(Math.random() * 2)

   if (randomNum == 0) {
      resolve("done")
   } else {
      reject("failed")
   }
})
```

Using then/catch keywords

```
data
   .then(result => console.log(result))
   .catch(e => console.error(e))
```

Using async/await keywords

```
const getData = async () => {
   try {
      const result = await data
      console.log(result)
   } catch (e) {
      console.error(e)
   }
}

getData()
```

Multiple .then() and await keywords chaining

```
const first = () => {
   return new Promise((resolve, reject) => {
      setTimeout(() => {
         const random = true

         if (random) {
            resolve("done")
         } else {
            reject("failed")
         }
      }, 3000)
   })
}

const second = () => {
   return new Promise((resolve, reject) => {
      setTimeout(() => {
         const random = true

         if (random) {
            resolve("done")
         } else {
            reject("failed")
         }
      }, 2000)
   })
}

```

Using then/catch keywords

```
first()
   .then(result => {
      console.log(result)
      return second()
   })
   .then(result => console.log(result))
   .catch(e => console.error(e))
```

Using async/await keywords

```
const getData = async () => {
   try {
      // const result1 = await first()
      // console.log(result1)

      // const result2 = await second()
      // console.log(result2)

      // const result = await Promise.all([first(), second()])
      // const result = await Promise.allSettled([first(), second()])
      // const result = await Promise.race([first(), second()])
      const result = await Promise.any([first(), second()])
      console.log(result)
   } catch (e) {
      console.error(e)
   }
}

getData()
```

**How async/await works**

<hr/>

```
const func = () => {
   return new Promise((resolve, reject) => {
      const random = true

      random ? resolve("done") : reject("failed")
   })
}
```

async returns promise and await waits for the promise

```
const getData = async () => {
   try {
      const res = await func()

      console.log(res)
   } catch (e) {
      console.error(e)
   }
}

getData()
```

**Callbacks**

<hr/>

A callback is simply a function passed as an argument to another function — and then executed later inside that function.
<br/>
Asynchronous callback - Replaced by Promises / async–await
<br/>
Synchronous callback - Still useful and widely used

### Key Differences in Node.js Context

In Node.js, the first parameter of a callback is ALWAYS the error object

```
const fs = require("fs")

fs.readFile("README.md", "utf-8", (err, data) => {
   if (err) return console.log(err.message)
   console.log(data)
})
```

Node.js provides `util.promisify()` to convert callback-based functions to promises

```
const util = require("util")
const fs = require("fs")

const readFilePromise = util.promisify(fs.readFile)

const readFile = async () => {
   try {
      const data = await readFilePromise("README.md", "utf-8")
      console.log(data)
   } catch (e) {
      console.error(e.message)
   }
}

readFile()
```

Many modern Node.js APIs now offer built-in promise versions

```
const fs = require("fs").promises

const data = async () => {
   try {
      const res = await fs.readFile("README.md", "utf-8")
      console.log(res)
   } catch (e) {
      console.log(e.message)
   }
}

data()
```

EventEmitter - Node.js heavily uses the EventEmitter pattern for async operations

```
const EventEmitter = require("events")

const emitter = new EventEmitter()

// you register the listener once, and you use (trigger) it whenever you want.
emitter.on("info", (name) => {
   console.log(`hello my name is ${name}`)
})

emitter.emit("info", "Tazo")
emitter.emit("info", "Nino")
```

Streams - streams are a Node.js-specific async pattern for handling large data

```
const fs = require("fs")
const readStream = fs.createReadStream("README.md", "utf-8")

readStream.on("data", (chunk) => {
   console.log(chunk)
})

readStream.on("end", () => {
   console.log("reading file finished")
})

readStream.on("error", (e) => {
   console.log(e.message)
})
```

<br/>

## How Node.js Single-Threaded, Non-Blocking Architecture Works

> Node.js is a JavaScript runtime environment that allows you to execute JavaScript code outside of a web browser. It's built on Chrome's V8 JavaScript engine and enables developers to use JavaScript for server-side programming.

> V8 JavaScript Engine: V8 is Google's open-source JavaScript engine that compiles JavaScript code directly into machine code for fast execution. It's the same engine that powers Google Chrome. (primarily written in C++)

> libuv: libuv is a multi-platform support library that provides Node.js with its asynchronous I/O capabilities and event loop. (written in C)

> C++ bindings are the bridge that connects JavaScript code (which runs in V8) to lower-level system operations (handled by libuv and the operating system).

**Node.js Starts Up. When you run `node app.js`**

-  Node.js process launches
-  Main thread is created (where your JavaScript runs)
-  V8 engine initializes on the main thread
-  Libuv initializes with its thread pool (4 worker threads by default)

**V8 Compiles Your Code On the main thread**

-  V8 parses your JavaScript into machine code

**Synchronous Code Runs First**

-  All synchronous code executes immediately, line by line. The main thread processes this sequentially on the call stack.

**Async Operations Get Handed Off**

-  V8 recognizes an async operations
-  Node.js bindings connect V8 to Libuv
-  The operation is registered with Libuv along with the callback
-  V8 keeps going - doesn't wait! (non-blocking)

**Libuv Handles the Async Work**

-  Heavy I/O Operations
-  Network Operations
-  Timers

**Event Loop Starts**

Once all synchronous code finishes:

-  Call stack is empty
-  Event loop takes over
-  Continuously cycles through 6 phases

**Event Loop Phases**

Between Every Phase: Check Microtasks!<br/>
Note: Microtasks run between phases and after each callback

-  Empty the `process.nextTick()` queue (highest priority)
-  Empty the Promise callbacks queue

<br/>

-  Phase 1: TIMERS
-  Phase 2: PENDING CALLBACKS
-  Phase 3: IDLE, PREPARE
-  Phase 4: POLL (Most Important)
-  Phase 5: CHECK
-  Phase 6: CLOSE CALLBACKS

Then loops back to Phase 1 (Timers) and repeats!

**Callbacks Execute on V8**

-  Libuv places it in the correct phase queue
-  Event loop picks it up during that phase
-  Callback is pushed back to V8's call stack
-  V8 executes it on the main thread
-  Any new async operations start the process over

**Node Modules**

Modules in Node.js are self-contained units of code that can be reused across your application. They help you organize code into separate files and manage dependencies.

Types of Modules in Node.js

-  Core Modules (Built-in) (fs, http, path, crypto)
-  Local Modules (Your Own Code) Files you create in your project
-  Third-party Modules (npm packages) External libraries installed via npm (express, axios)

## Critical Things Backend Developers Must Know

### Don't Block the Event Loop

`server.js` file

```
const express = require("express")
const { Worker } = require("worker_threads")
const app = express()
const PORT = process.env.PORT || 3500

app.get("/", (req, res) => {
   // This route takes 4ms to complete
   res.send("Hello server!")
})

app.get("/slow-page", (req, res) => {
   // This route takes 8s to complete
   const worker = new Worker("./worker-thread.js")

   worker.on("message", (j) => {
      res.send(`Hello slow page! ${j}`)
   })
})

app.listen(PORT, () => console.log(`Server is running on port: ${PORT}`))
```

`worker-thread.js` file

```
const { parentPort } = require("worker_threads")

let j = 0

for (let i = 0; i < 10000000000; i++) {
   j++
}

parentPort.postMessage(j)
```

> Slow-page blocks the event loop. Nothing can be completed untile slow-page completes on the main thread. So worker-thread.js file creates new thread and runs this heavy computation there. So main thread isn't blocked!

### Understanding Async Patterns

```
const fs = require("fs")
const path = require("path")

// callback (old-style)
fs.readFile(path.join(__dirname, "text.txt"), "utf-8", (err, data) => {
   if (err) throw err
   console.log(data)
})

// promises
fs.promises.readFile(path.join(__dirname, "text.txt"), "utf-8")
   .then(result => console.log(result))
   .catch(e => console.error(e))

// async/await (modern)
const readFile = async () => {
   try {
      const result = await fs.promises.readFile(path.join(__dirname, "text.txt"), "utf-8")
      console.log(result)
   } catch (e) {
      console.error(e)
   }
}

readFile()
```

### Concurrency vs Parallelism

**Concurrency:** Doing many things at once, but not necessarily simultaneously.<br/>
**Parallelism:** Doing multiple tasks at the same exact time.

### Memory Management

### Error Handling

```
process.on("uncaughtException", (err) => {
   console.error("Uncaught exception:", err)
   // Clean up, then exit
   process.exit(1)
})

process.on("unhandledRejection", (reason, promise) => {
   console.error("Unhandled rejection:", reason)
})

// Always handle errors in async code (catch block) or pass to error middleware
```

### Clustering for Multi-Core Systems

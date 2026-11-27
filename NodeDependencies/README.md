# Node.js Dependencies

Node.js relies on several powerful underlying technologies to provide its functionality. Below are some of the most important dependencies:

---

### V8

Node.js developed on Chrome's V8 javascript engine that compiles the javaScript code directly into the native machine code. V8 takes your JavaScript code and converts it into instructions your computer can understand directly, making Node.js applications run efficiently. This is similar to how Chrome uses V8 to execute JavaScript on web pages.

---

### libuv

`libuv` is a C-based library that provides Node.js with its asynchronous, non-blocking I/O capabilities. It handles:

- File system operations
- Networking
- Timers
- Thread pool
- Event loop

Thanks to `libuv`, Node.js can perform many operations concurrently, even though the main JavaScript thread is single-threaded.

## In practice

When an upload service slows down under load, a CPU profile can reveal time spent in JavaScript running on V8. A separate source of delay is work queued in libuv's thread pool. Some file system and cryptography operations use that pool, so heavy activity in one can delay the other. [Node.js guide to the event loop and worker pool](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)

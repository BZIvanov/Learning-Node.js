# Getting started

Node.js is a JavaScript runtime designed for asynchronous, event-driven execution.

## Prerequisites

Install Node.js 26.x to follow this repo. Check your installed version with this command.

```bash
node -v
```

The version should start with `v26.`.

## Using the Node.js REPL

REPL stands for:

- Read – reads user input
- Eval – evaluates the input
- Print – prints the result
- Loop – loops back to read more input

To start the REPL, simply run:

```bash
node
```

At the `>` prompt, type `2 + 3` and press Enter. The REPL prints `5` and gives you a new prompt. Type `.exit` to return to your terminal.

## Running a JavaScript file

Let's create a simple file and run it using Node.js.

**Step 1. Create a file**

Create a new folder for this exercise and save the following code as `app.js`.

```js
console.log("Hello from app.js");
```

**Step 2. Run the file**

Open your terminal in the folder containing `app.js` and run this command.

```bash
node app.js
```

You should see `Hello from app.js` in your terminal.

## Try it with a command-line argument

Replace the contents of `app.js` with this version.

```js
const name = process.argv[2] ?? "world";
console.log(`Hello, ${name}!`);
```

```bash
node app.js Ada
```

You should see `Hello, Ada!`. The first two entries in `process.argv` are the paths to Node.js and your script. The first argument you pass to the script is at index `2`. What do you expect to see if you run `node app.js` without `Ada`? Run it to check your prediction. [Node.js documentation for `process.argv`](https://nodejs.org/download/release/latest-v26.x/docs/api/process.html#processargv)

## Global objects and module variables

Global objects such as `process` and `console` are available in both CommonJS and ECMAScript modules. Use `process` to read command-line arguments or environment variables, and `console` to print messages.

Node.js also provides variables within each CommonJS module. For example, `module.exports` controls what the module exports, `__dirname` is the path to the module's directory, and `__filename` is the path to the module file. [Node.js documentation for global objects](https://nodejs.org/download/release/latest-v26.x/docs/api/globals.html)

## In practice

A support script can take an order ID from `process.argv` and print its current status. The same script can look up any order from a terminal or a scheduled job, with the ID supplied at run time.

# Contributing to Learning Node.js

Help learners understand Node.js and its applications through short explanations, runnable examples, and small experiments. Use official documentation for API details and link directly to the relevant sections for further reading.

## Repository layout

- The root `README.md` is the recommended learning path. Topic directories have their own `README.md` and may include scripts, a `demos/` directory, or standalone projects such as `TypeScript/api-demo`.
- Place new material in the closest existing topic. Link new demos from the topic README with a sentence about what they teach. Add new top-level topics to the root learning path where their prerequisites fit.
- Run commands from the relevant topic or demo directory. Each demo with a `package.json` has its own dependencies and scripts.

## Writing lessons

- Start with what the learner will do and why it matters. Define unfamiliar terms before using them.
- Include an `In practice` example when a topic has a concrete application. Describe the task, how the Node.js feature helps, and what changes for users or operations. Link to an existing demo when it illustrates the same mechanism.
- Give learners enough to run the example on their own. Include the working directory, prerequisites, commands, and what they should see. For demos that start a server or write files, explain how to stop the server or identify where the output goes.
- When it helps teach the concept, add a short experiment that changes one thing and asks the learner to predict the result.
- Check version-sensitive claims against the relevant official Node.js or library documentation. Link to the Node.js 26.x API reference for core APIs and use relative links for material within this repo. Keep explanations and runnable code in sync.

## Writing demos

- Use Node.js 26.x for examples and verification. State any demo-specific Node.js version or platform requirements. Label shell-specific commands when they are required.
- Prefer built-in modules for core Node.js concepts and use the `node:` prefix in new examples. Match the surrounding module system and style in existing demos. For new demos, make the CommonJS or ESM setup clear when it affects how learners run the code.
- Keep dependencies local to the demo. Use external packages or services when they serve the lesson. Document any required configuration and use placeholders for credentials.
- Make errors and resource cleanup visible where they matter to the example. Explain intentional pitfalls next to the code and show the usual approach when the lesson calls for it.

## Checking changes

- Run the changed example using the documented commands and compare the result with the lesson. For packaged demos, use the relevant scripts from their own `package.json`.
- Check that local links, paths, filenames, commands, and sample output match what is in the repo. Report the Node.js version used and any steps you could only verify partially.

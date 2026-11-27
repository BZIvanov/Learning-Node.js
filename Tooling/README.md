# Tooling

## Prettier

To setup Prettier install the package `prettier` and create `.prettierrc` config file where you can configure the rules.

You should also install the VS Code `Prettier` extension.

## ESLint

To setup ESLint install the package `eslint` and run `npx eslint --init`. The default configuration will be generated based on your selections during setup. Later you can further extend it with additional plugins and rules.

You should also install the VS Code `ESLint` extension.

## Gulp

[Gulp](https://gulpjs.com/) is a task runner for automating repetitive tasks in development.

## In practice

A team maintaining an Express API can run ESLint and Prettier checks in CI before merging. ESLint can catch issues such as unused variables, and Prettier keeps formatting consistent across changes so reviews can focus on behavior. [TypeScript tooling demo](ts-eslint-prettier/README.md)

## Content of this section

- **css-minification** - minify css with gulp
- **ts-eslint-prettier** - setup TypeScript with ESLint and Prettier

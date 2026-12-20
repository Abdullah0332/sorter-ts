# sorter-ts

A TypeScript exercise that shares one bubble sort between different data structures through an abstract class.

## How it works

The abstract class `Sorter` contains `sort()`. Each collection extends it and supplies `length`, `compare()` and `swap()`:

- `NumbersCollection` sorts an array of numbers
- `CharactersCollection` sorts the letters of a string, ignoring case
- `LinkedList` sorts a singly linked list of numbers

`src/index.ts` sorts one example of each and prints the results.

## Built with

- TypeScript
- concurrently and nodemon

## Project structure

```
src/      TypeScript source
build/    compiled JavaScript
```

## Getting started

The TypeScript compiler is not in `package.json`, so `tsc` has to be installed separately:

```bash
npm install -g typescript
npm install
npm start
```

`npm start` compiles in watch mode and reruns `build/index.js` after each change. To run the compiled files in the repository without compiling, use `node build/index.js`.

## Status and limitations

- Learning project from 2021. It uses older library versions and is not actively developed.
- It is a console example with fixed input and has no tests.

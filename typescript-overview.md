# Typescript overview

Typescript is, essentially, Javascript plus type annotations. It's a strict superset of Javascript syntax, and in general tries to stick as close to the original as possible. Typescript code is compiled into Javascript, which is then executed by the Node runtime.

## Type annotations
Type annotations tell the compiler what the type of your variables. They look like this:

```typescript
let activeJob: Job = new Job();
```
and like this:
```typescript
function negate(value: number): number {
  return -value;
}
```
and like this:
```typescript
class Job {
  private _id: number;
  private _name: string;
}
```

## Inferred types
Type annotations are usually not required for the return types of functions or for variables that are initialized with a value. The compiler will infer the appropriate type:

```typescript
let activeJob = new Job(); // activeJob has type `Job`

function negate(value: number) {
  return -value;  // negate() has inferred return type `number`
}

class Job {
  private _id: number;
  private _name = 'Default job name'; // _name has inferred type `string`
}
```

## Modules

Typescript uses a different module system ([ES6 modules](https://www.typescriptlang.org/docs/handbook/modules.html)) than the one that Node uses (`require()`, `module.exports`, etc.).

### Exporting from a module

Instead of setting `module.exports`, use the `export` keyword in front of any declaration you want to be accessible by other modules:

```typescript
export const BOUNCE_DURATION = 250;

export function bounceBall(ball: Ball) {
  // ...
}

export class Ball {
  // ...
}
```

There's special syntax for the "default" export (`export default <foo>`), which is intended for modules that only export a single thing, but it's use is not recommended. Just use `export`, even if you're only exporting one thing.

### Importing other modules

There are 4 different syntaxes for importing from other modules:

```typescript
// Importing from another Typescript module (two options)
import { bounceBall, Ball } from './ball';
import * as ball from './ball';

// Import an NPM module that has a typings definition
import express = require('express');

// Import an NPM module that doesn't have a typings definition
const uncheckedModule = require('uncheckedModule');
```

## Typings for NPM modules

In order to use NPM modules in Typescript, you need to install the typing definitions for that module. It tells the compiler what the module's public interface is. Look up the module you want to use in [TypeSearch](https://microsoft.github.io/TypeSearch/) and then `npm install` the path it gives you. Note that these type definitions are usually written by third parties and so can be fallible.

If a typing doesn't exist for your NPM module, you'll need to use Node-style imports:

```typescript
const myModule = require('myModule');
```

Unfortunately, this means that any code that interacts with this module won't benefit from type-checking.

## Strict null checks & no implicit any

https://www.typescriptlang.org/docs/handbook/compiler-options.html
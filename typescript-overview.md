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

Typescript uses the (relatively new) [ES6 module system](https://www.typescriptlang.org/docs/handbook/modules.html). It also has a separate, older, concept of "namespaces", which you should ignore.

To allow other modules to use something in your module, use the `export` keyword:

```typescript
export const BOUNCE_DURATION = 250;

export function bounceBall(ball: Ball) {
  // ...
}

export class Ball {
  // ...
}
```

To use code from another module, use the `import` keyword. There are two forms:

```typescript
import { BOUNCE_DURATION, bounceBall } from './ball';
import * as ball from './ball';

console.log(BOUNCE_DURATION);

let myBall = new ball.Ball();
```

There is a third syntax for `export default` / `import Ball from './ball'`, but its usage is discouraged in our codebase.

## Importing NPM modules

NPM modules are written using Node's module syntax, and so need to be imported using the special `import foo = require()` syntax:

```typescript
import express = require('express');
// vs
import { Ball } from './ball';
```

## Getting typings for NPM modules

In order to use NPM modules in Typescript, you need to install the typing definitions for that module. Look up the module you want to use in [TypeSearch](https://microsoft.github.io/TypeSearch/) and then `npm install` the path it gives you. These type definitions are usually written by third parties and so can be fallible.

If a typing doesn't exist for your NPM module, you'll need to use Node-style imports:

```typescript
const myModule = require('myModule');
```

Unfortunately, this means that any code that interacts with this module won't benefit from type-checking.

## Strict null checks & no implicit any

https://www.typescriptlang.org/docs/handbook/compiler-options.html
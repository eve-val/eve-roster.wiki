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
Type annotations are usually not required for variables that are initialized with a value, or for function return types. The compiler will infer the appropriate type:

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


Type annotations are required for function parameters and class members without default initializers, but the compiler can usually infer the type of variables that are declared with 
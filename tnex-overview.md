# Tnex Overview
You interact with the database via `Tnex`, a typesafe wrapper around [Knex](http://knexjs.org/). Tnex supports most of the same functions as Knex, which a few differences to ensure type safety (detailed below).

The basic idea behind Tnex is that each table in your database is represented by a Typescript class. This class defines the table's schema. Tnex then enforces that all of your DB operations are compatible with that schema.

## Step 1: Define your table schema

Each table is represented by a Typescript class. A table declaration has three parts:
```typescript
// 1. Declare class: defines table schema
export class Dog {
  dog_id = number();
  dog_name = string();
  dog_owner = nullable(number());
}

// 2. Create instance: passed to tnex methods
export const dog = new Dog();

// 3. Register table: associates schema with table name
register('dog', dog);
```
* Each class property defines a column in the table.
* Each property must be prefixed with the same _table prefix_. You can choose whatever prefix you want, as long as it's globally unique.
* **The prefixes should only appear in your class definitions**; they shouldn't be part of your actual column names.
* Note the use of the `nullable()` function to define a nullable column.

## Step 2: Use your schema when interacting with Tnex

```typescript
import { Dog, dog } from './tables';
import { Tnex, val } from './tnex';

function getOwnedDogs(db: Tnex, owner: number): Promise<Dog[]> {
  return db
      .select(dog)
      .columns(
          'dog_id',
          'dog_name',
          'dog_owner',
          )
      .where('dog_owner', '=', val(owner))
      .run();
}
```
Notes:
* Unlike with Knex, we use the `columns()` function to specify which columns we want to select.
* We have to call `run()` when we've completed our call chain (or we won't get a Promise back).
* We don't need to explicitly specify the return type of this function; Typescript can figure out the right answer by itself. It's included here to point out the difference between the type (`Dog`) and the instance (`dog`).
* If you _don't_ specify the return type, the inferred return type will be slightly different (although equally accurate): `Promise<Pick<Dog, 'dog_id'|'dog_name'|'dog_owner'>>`. 
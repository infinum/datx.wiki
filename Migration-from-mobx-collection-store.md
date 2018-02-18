## TypeScript or JavaScript with decorators

### Model definition

```diff
-- import { Collection, Model } from 'mobx-collection-store';
++ import { Collection, Model, prop } from 'datx';
   import { computed } from 'mobx';

   class Person extends Model {
     public static type = 'person';
--   public static refs = {
--     spouse: 'person',
--     pets: {model: 'pet', property: 'owner'}
--   };

--   public static defaults = {
--     firstName: undefined, // Required to make the props observable
--     lastName: undefined, // Required to make the props observable
--     age: 0
--   };

++   @prop
     public firstName: string;

++   @prop
     public lastName: string;

++   @prop.defaultValue(0)
     public age: number;

++   @prop.toOne(Person)
     public spouse: Person;

++   @prop.toMany(Pet, 'owner')
     public pets: Array<Pet>;

     @computed public get fullName(): string {
       return `${this.firstName} ${this.lastName}`;
     }
   }
```

For `@prop` details check out the [prop documentation](prop).

### Properties

### Methods

## JavaScript without decorators

```diff
-- import { Collection, Model } from 'mobx-collection-store';
++ import { Collection, Model, setupModel } from 'datx';
   import { computed } from 'mobx';


-- class Person extends Model {
++ setupModel(Model, {

--   public static type = 'person';
++   type: 'person',

--   public static refs = {
++   references: {
       spouse: 'person',
       pets: {model: 'pet', property: 'owner'}
--   };
++   },

--   public static defaults = {
++   fields: {
       firstName: undefined, // Required to make the props observable
       lastName: undefined, // Required to make the props observable
       age: 0
--   };
++   }
   }
```

### Model definition

### Properties

### Methods
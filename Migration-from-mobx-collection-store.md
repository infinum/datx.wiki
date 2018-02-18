## TypeScript or JavaScript with decorators

### Model definition

```diff
-- import { Collection, Model } from 'mobx-collection-store';
++ import { Collection, Model, prop } from 'datx';
   import { computed } from 'mobx';

   class Person extends Model {
     public static type = 'person';
--   public static refs = {spouse: 'person', pets: {model: 'pet', property: 'owner'}};
--   public static defaults = {firstName: undefined, lastName: undefined}; // Required to make the props observable

++   @prop
     public firstName: string;

++   @prop
     public lastName: string;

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

### Model definition

### Properties

### Methods
## Model definition

This is a complete migration guide. If you want to move to `datx` as fast and possible and then refactor later, check out [`CompatCollection`](CompatCollection) and [`CompatModel`](CompatModel).

### TypeScript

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

### JavaScript without decorators

```diff
-- import { Collection, Model } from 'mobx-collection-store';
++ import { Collection, Model, setupModel } from 'datx';
   import { computed } from 'mobx';


-- class Person extends Model {
++ const Person = setupModel(Model, {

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

## Properties

### Removed properties

#### Reference id
Reference ids are not anymore exposed in the format `model.<referenceName>Id`, e.g. `john.spouseId`. Instead, they are exposed in the `meta` property for Model (e.g. `john.meta.ref.spouse`) or with `getRefId` method for PureModel (e.g. `getRefId(john, 'spouse')`).

#### Snapshot

The snapshot has moved to the `meta` property for Model class (`john.meta.snapshot`) or to the `modelToJSON` method for PureModel (`modelToJSON(john)`).

### Model class

The Model class is exposing a `meta` property that contains the following:

* `id` - model id
* `type` - model type
* `collection` - the collection this model belongs to
* `original` - a reference to the original model if this is a clone
* `snapshot` - the model snapshot
* `refs` - a key-value object that contains the id values of all referenced models

### PureModel class

The PureModel class doesn't expose anything directly. Instead, you need to use helper methods:

* `id` - `getModelId(model)`
* `type` - `getModelType(model)`
* `collection` - `getModelCollection(model)`
* `original` - `getOriginalModel(model)`
* `snapshot` - `modelToJSON(model)`
* `refs` - `getRefId(model, property)`

## Methods
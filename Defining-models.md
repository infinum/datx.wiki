**Note:** If you're defining your own models, you also need to update the [collection configuration](Configuring-the-collection).

***

# TypeScript (or JavaScript with decorators)

The models can be defined by extending the [`Model`](Model) class. When extending the [`Model`](Model) class, the minimal thing you should do is to define a unique [`type`](Model#static-type) (can be either a number or a string):

```typescript
import {Model} from 'datx';

class Person extends Model {
  static type = 'person';
}
```

Other things that should be defined are props and their default values or [References](References):

```typescript
import {Model, prop} from 'datx';

class Pet extends Model {
  static type = 'pet';

  @prop name: string;
  @prop.defaultValue(0) age: number;
  @prop.toOne(Person) owner: Person;
}
```

In order to ensure some properties are always observables, you should define them with the `prop` decorator.

# JavaScript without decorators

The models can be defined by extending the [`Model`](Model) class. When extending the [`Model`](Model) class, the minimal thing you should do is to define a unique [`type`](Model#static-type) (can be either a number or a string):

```javascript
import {Model} from 'datx';

class Person extends Model {
  static type = 'person';
}
```

Other things that should be defined are props and their default values or [References](References):

```javascript
import {Model, setupModel} from 'datx';

setupModel(Model, {
  type: 'pet',
  references: {
    owner: Person,
  },
  fields: {
    name: undefined,
    age: 0,
  },
});
```

In order to ensure some properties are always observables, you should define them in the `fields` object.
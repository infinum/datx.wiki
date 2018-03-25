A mixin is a function that receives a class (collection, model, or anything else) and returns the enhanced class. It's very similar to the [higher-order components (HOC)](https://reactjs.org/docs/higher-order-components.html) in React.

# Boilerplate

## Model AND Collection

```typescript
import {ICollectionConstructor, IModelConstructor, isCollection, isModel, PureCollection, PureModel} from 'datx';

import {decorateCollection} from './decorateCollection';
import {decorateModel} from './decorateModel';

export function myAswesomeMixin<T extends PureModel>(
  Base: IModelConstructor<T>,
): IModelConstructor<T & IModelWithMixin>;

export function myAswesomeMixin<T extends PureCollection>(
  Base: ICollectionConstructor<T>,
): ICollectionConstructor<T & ICollectionWithMixin>;

export function myAswesomeMixin<T extends PureModel|PureCollection>(
  Base: IModelConstructor<T>|ICollectionConstructor<T>,
) {
  if (isModel(Base)) {
    return decorateModel(Base as typeof PureModel);
  } else if (isCollection(Base)) {
    return decorateCollection(Base as typeof PureCollection);
  }

  throw new Error('The instance needs to be a model or a collection');
}
```

## Model only (or collection only)

```typescript
import {IModelConstructor, isModel, PureModel} from 'datx';

export function myAswesomeMixin<T extends PureModel>(Base: IModelConstructor<T>) {
  const BaseClass = Base as typeof PureModel;

  if (!isModel(Base)) {
    throw error('Needs to be a model');
  }

  class MyDecoratedModel extends BaseClass implements IModelWithMixin<T> {
    public awesome: boolean = true;
  }

  return MyDecoratedModel as IModelConstructor<IModelWithMixin<T> & T>;
}
```

**Note:** The important things to note here (TypeScript specific) is to define multiple interfaces for the decorator function if needed, and to define the `IModelWithMixin` and `ICollectionWithMixin` intrefaces (of course, the naming is not important).

# Enhancing a model

```typescript
export function decorateModel(BaseClass: typeof PureModel) {

  class MyDecoratedModel extends BaseClass {
	public awesome: boolean = true;
  }

  return MyDecoratedModel as typeof PureModel;
}
```

# Applying a mixin

```typescript
import { Model } from 'datx';
import myAswesomeMixin from 'my-awesome-mixin';

class Person extends myAswesomeMixin(Model) { /* ... */ }
```
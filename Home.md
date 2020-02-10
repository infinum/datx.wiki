## 🚨🚨🚨 This docs wiki is deprecated. Please use [the new docs page](https://datx.dev/) instead 🚨🚨🚨

# datx

DatX is an opinionated data store for use with the [MobX](https://mobx.js.org/) state management library. It features support for simple observable property definition, references to other models and first-class TypeScript support.

The library is still work in progress, but it's feature complete. You can track the v1.0 status using the [v1.0 milestone](https://github.com/infinum/datx/milestone/1).

***

## Basic usage

```typescript
import { Collection, Model, prop } from 'datx';
import { computed } from 'mobx';

class Person extends Model {
  public static type = 'person'; // Unique name of the model class

  @prop name: string; // A normal observable property without a default value
  @prop surname: string;
  @prop.toOne(Person) spouse?: Person; // A reference to a Person model

  @computed get fullName() { // Standard MobX computed props
    return `${this.name} ${this.surname}`;
  }
}

class AppData extends Collection {
  public static types = [Person]; // A list of models available in the collection
}

const store = new AppData();
const john = store.add(new Person({name: 'John', surname: 'Smith'})); // Add a model instance to the store
const jane = store.add({name: 'Jane', surname: 'Smith', spouse: john}, Person); // Add a model to the store
```

## Getting started

Note: `datx` has a peer dependency to `mobx@^4.2.0` or `mobx@^5.5.0`, so don't forget to install the latest MobX version:

```bash
npm install --save datx mobx
```
  * [Installation](Installation)
  * [Defining models](Defining-models)
  * [References](References)
  * [Configuring the collection](Configuring-the-collection)
  * [Using the collection](Using-the-collection)
  * [Persisting data locally](Persisting-data-locally)

## Concepts

The library contains two main classes - [`Model`](Model) and [`Collection`](Collection).

A collection contains models of any kind (they should however be listed in the `types` property), while a model can be in a single collection (but doesn't need to be in any).

Models also include some useful [methods](withActions) and [properties](withMeta), but if they're in collision with your data/logic, you can use a [`PureModel`](PureModel) class.

## Mixins

Mixins are additional plugins that can enhance the regular models and collections. Available mixins:
* [`withActions`](withActions) (model) - Adds some helper methods to the model - already included in the `Model` class, but not in the `PureModel` class
* [`withMeta`](withMeta) (model) - Adds some helpful meta data to the model - already included in the `Model` class, but not in the `PureModel` class
* [`datx-jsonapi`](Mixin-JSONAPI) (model and collection) - Adds the [JSON API](http://jsonapi.org/) features to the model and collection

To check out what are the planed future mixins, check out [the issues](https://github.com/infinum/datx/labels/mixins).

Want to make your own mixin? Check out [the guide](Building-your-own-mixin).

## API reference

  * [Collection](Collection)
  * [Model](Model)
  * [View](View)
  * [prop](prop)
  * [PureModel](PureModel)
  * [Model utils](Model-utils)
  * [Lib utils](Lib-utils)
  * [TypeScript interfaces](Interfaces)

***

[![Build Status](https://travis-ci.org/infinum/datx.svg?branch=master)](https://travis-ci.org/infinum/datx)

Package | npm version | dependency status | dev dependency status
--------|-------------|-------------------|----------------------
datx | [![npm version](https://badge.fury.io/js/datx.svg)](https://badge.fury.io/js/datx) | [![Dependency Status](https://david-dm.org/infinum/datx.svg?path=packages/datx)](https://david-dm.org/infinum/datx?path=packages/datx) | [![devDependency Status](https://david-dm.org/infinum/datx/dev-status.svg?path=packages/datx)](https://david-dm.org/infinum/datx?path=packages/datx#info=devDependencies)
datx-jsonapi | [![npm version](https://badge.fury.io/js/datx-jsonapi.svg)](https://badge.fury.io/js/datx-jsonapi) | [![Dependency Status](https://david-dm.org/infinum/datx.svg?path=packages/datx-jsonapi)](https://david-dm.org/infinum/datx?path=packages/datx-jsonapi) | [![devDependency Status](https://david-dm.org/infinum/datx/dev-status.svg?path=packages/datx-jsonapi)](https://david-dm.org/infinum/datx?path=packages/datx-jsonapi#info=devDependencies)
datx-utils | [![npm version](https://badge.fury.io/js/datx-utils.svg)](https://badge.fury.io/js/datx-utils) | [![Dependency Status](https://david-dm.org/infinum/datx.svg?path=packages/datx-utils)](https://david-dm.org/infinum/datx?path=packages/datx-utils) | [![devDependency Status](https://david-dm.org/infinum/datx/dev-status.svg?path=packages/datx-utils)](https://david-dm.org/infinum/datx?path=packages/datx-utils#info=devDependencies)

## License

The [MIT License](LICENSE)

## Credits

datx is maintained and sponsored by
[Infinum](http://www.infinum.co).

<img src="https://infinum.co/infinum.png" width="264">

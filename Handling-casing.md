If your API is using `snake_case` or `kebab-case` property names and you don't want to use them in your project (for consistency reasons), here is an simple example how to handle this:

## Casing converter
The converter is using the [lodash](https://lodash.com) library and in this case, it will convert between `camelCase` and `snake_case`:
```typescript
import camelCase from 'lodash/camelCase';
import isArray from 'lodash/isArray';
import isObject from 'lodash/isObject';
import map from 'lodash/map';
import mapKeys from 'lodash/mapKeys';
import mapValues from 'lodash/mapValues';
import snakeCase from 'lodash/snakeCase';

/**
 * Deep iteration trough an object and transformation
 *
 * @param obj - Object that needs to be Transformed
 * @param transformer - Transformer function
 * @return Transformed object
 */
export function iterator(
  obj: object | undefined,
  transformer: typeof snakeCase | typeof camelCase,
): object | undefined {
  if (isArray(obj)) {
    return map(obj, (value) => iterator(value, transformer));
  } else if (isObject(obj)) {
    const copy = mapValues(obj, (value) => iterator(value, transformer));

    return mapKeys(copy, (_, key) => transformer(key));
  }

  return obj;
}

/**
 * Transform all object keys to snake_case
 *
 * @param obj - Object that needs to be sent tot he API
 * @return Transformed object
 */
export function apify(obj?: object) {
  return iterator(obj, snakeCase);
}

/**
 * Transform all object keys to camelCase
 *
 * @param obj - Object received from the API
 * @return Transformed object
 */
export function deapify(obj?: object) {
  return iterator(obj, camelCase);
}
```

## Usage of the converter
The converter can be used trough the network transformers:

```typescript
import { config, ICollectionFetchOpts, IRawResponse } from 'datx-jsonapi';

import { apify, deapify } from './apify';

config.transformResponse = (opts: IRawResponse) => {
  return {...opts, data: deapify(opts.data)};
};

config.transformRequest = (opts: ICollectionFetchOpts) => {
  return {...opts, data: apify(opts.data)};
};
```
**Since mobx-jsonapi-store is relying on mobx-collection-store, you also need to apply the [mobx-collection-store migration](Migration-from-mobx-collection-store).**

# Model and Collection definition

Model and Collection definition examples use [`Model`](Model) and [`Collection`](Collection), but it would work the same way for [`CompatModel`](CompatModel), [`PureModel`](PureModel), or [`CompatCollection`](CompatCollection).

## TypeScript

```diff
-- import { Store, Record } from 'mobx-jsonapi-store';
++ import { Collection, Model } from 'datx';
++ import { jsonapi } from 'datx-jsonapi';

// Collection definition
-- class AppStore extends Store { /* ... */ }
++ class AppStore extends jsonapi(Collection) { /* ... */ }

// Model definition
-- class Person extends Record { /* ... */ }
++ class Person extends jsonapi(Model) { /* ... */ }
```

## JavaScript without decorators

```diff
-- import { Store, Record } from 'mobx-jsonapi-store';
++ import { Collection, Model } from 'datx';
++ import { jsonapi } from 'datx-jsonapi';

// Collection definition
-- class AppStore extends Store { /* ... */ }
++ class AppStore extends jsonapi(Collection) { /* ... */ }

// Model definition
-- class Person extends Record { /* ... */ }
++ setupModel(jsonapi(Model), { /* ... */ });
```

# Store changes

Same:
* `sync` - Stays the same
* `destroy` - Stays the same

Changes:
* `fetch` - Second argument (`force`) moved to the options object as the `skipCache` property
* `fetchAll` - Second argument (`force`) moved to the options object as the `skipCache` property
* `request` - Stays the same, but will be cached if it's a 'GET' method, unless `skipCache` is set to `true`

# Record changes

Same:
* `save` - Stays the same

Changed:
* `getMeta` - Use [`getModelMeta`](JSONAPI-Utils#getmodelmeta)
* `getLinks` - Use [`getModelLinks`](JSONAPI-Utils#getmodellinks)
* `fetchLink` - Use [`fetchModelLink`](JSONAPI-Utils#fetchmodellink)
* `getRelationshipLinks` - Use [`getModelRefLinks`](JSONAPI-Utils#getmodelreflinks)
* `fetchRelationshipLink` - Use [`fetchModelRefLink`](JSONAPI-Utils#fetchmodelreflink)
* `toJsonApi` - Use [`modelToJsonApi`](JSONAPI-Utils#modeltojsonapi)
* `saveRelationship` - Use [`saveRelationship`](JSONAPI-Utils#saverelationship)
* `remove` - Renamed to [`destroy`](JSONAPI-Model)
* `setPersisted` - Removed

# Config changes

Same:
* `baseUrl` - Stays the same
* `fetchReference` - Stays the same
* `defaultFetchOptions` - Stays the same
* `paramArrayType` - Stays the same
* `baseFetch` - Stays the same
* `transformRequest` - Stays the same
* `transformResponse` - Stays the same

Changed:
* `defaultHeaders` - Removed in favour of `defaultFetchOptions`
* `storeFetch` - Removed in favour of `transformRequest` and `transformResponse`
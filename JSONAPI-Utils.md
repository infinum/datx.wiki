# Model utils

## fetchModelLink

```typescript
fetchModelLink<T extends IJsonapiModel = IJsonapiModel>(
  model: PureModel,
  key: string,
  requestHeaders?: IDictionary<string>,
  options?: IRequestOptions,
): Promise<Response<T>>;
```

Fetch a link defined on a model.

## fetchModelRefLink

```typescript
function fetchModelRefLink<T extends IJsonapiModel = IJsonapiModel>(
  model: PureModel,
  ref: string,
  key: string,
  requestHeaders?: IDictionary<string>,
  options?: IRequestOptions,
): Promise<Response<T>>;
```

Fetch a link defined on a model relationship.

## getModelLinks

```typescript
getModelLinks(model: PureModel): IDictionary<ILink>;
```

Get all links defined on a model.

## getModelMeta

```typescript
getModelMeta(model: PureModel): IDictionary<any>;
```

Get metadata defined on the model.

## getModelRefLinks

```typescript
getModelRefLinks(model: PureModel): IDictionary<IDictionary<ILink>>;
```

Get all links defined on a model relationship.

## getModelRefMeta

```typescript
getModelRefMeta(model: PureModel): IDictionary<any>;
```

Get metadata defined on a model relationship.

## modelToJsonApi
## saveModel
## saveRelationship

# Cache utils

## clearAllCache
## clearCacheByType
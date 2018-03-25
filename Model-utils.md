# assignModel

```typescript
assignModel<T extends PureModel>(model: T, key: string, value: any): void;
```

# updateModel

```typescript
updateModel<T extends PureModel>(model: T, data: IDictionary<any>): T;
```

Update the given model with a given key/value object. Exposed in the [`withActions`](withActions) mixin.

# cloneModel

```typescript
cloneModel<T extends PureModel>(model: T): T;
```

Clone the given model. Exposed in the [`withActions`](withActions) mixin.

# getModelCollection

```typescript
getModelCollection(model: PureModel): PureCollection|undefined;
```

Get the collection the given model belongs to. Exposed in the [`withMeta`](withMeta) mixin.

# getModelId

```typescript
getModelId(model: PureModel|IIdentifier): IIdentifier;
```

Get the model ID. Exposed in the [`withMeta`](withMeta) mixin.

# getModelType

```typescript
getModelType(model: IType|typeof PureModel|PureModel): IType;
```

Get the model type. Exposed in the [`withMeta`](withMeta) mixin.

# getOriginalModel

```typescript
getOriginalModel(model: PureModel): PureModel;
```

Get the original model instance (if the given model is a clone). Exposed in the [`withMeta`](withMeta) mixin.

# modelToJSON

```typescript
modelToJSON(model: PureModel): IRawModel;
```

Serialise the given model to a plain JavaScript object. Exposed in the [`withMeta`](withMeta) mixin.

# initModelRef

```typescript
initModelRef(obj: PureModel, key: string, options: IReferenceOptions, initialVal: TRefValue): void;
```

Add a new [dynamic reference](References#dynamic-references) to the given model.

# getRefId

```typescript
getRefId(model: PureModel, key: string): IIdentifier|Array<IIdentifier>;
```

Get the id/ids of the referenced models. Exposed in the [`withMeta`](withMeta) mixin.

# setRefId

```typescript
setRefId(model: PureModel, key: string, value: IIdentifier|Array<IIdentifier>): void;
```

Set the referenced models directly via the ID. This is rarely used. Instead, you should assign the model instances, either as a normal assignment, or by using the `assignModel` or `updateModel` functions.
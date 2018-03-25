# setupModel

```typescript
setupModel<IModel extends PureModel, IFields extends IDictionary<any>>(
  Base: IModelConstructor<IModel>,
  {
    fields,
    references,
    type,
    idAttribute,
    typeAttribute,
  }: {
    fields: IFields;
    references?: IDictionary<IReferenceOptions>;
    type?: IType;
    idAttribute?: string;
    typeAttribute?: string;
  } = {fields: {} as IFields},
);
```

Helper used to set up models [without using decorators](Defining-models#javascript-without-decorators).

# isCollection

```typescript
isCollection(obj: any): boolean;
```

Check if the given value is a datx collection instance.

# isModel

```typescript
isModel(obj: any): boolean;
```

Check if the given value is a datx model instance.
The `TControlValue<Value>` type is a wrapper of `Value` type. Value and defaultValue of each control is wrapped in this type.

It makes the value and all child props nullable.

For example:
```typescript
interface IValue {
  name: string;
  children: { name: string }[];
}

const value: TControlValue<IValue> = {
  name: undefined;
  children: [
    { name: 'name-1' },
    undefined,
    { name: undefined },
  ]
};
```
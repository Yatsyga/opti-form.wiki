The `createObject` method is fundamental in OptiForm for initializing control data. This method generates a control object tailored for object input types, which is then utilized by [`useOptiForm`](useOptiForm) to create and manage the actual form control. By using `createObject`, developers can efficiently set up a controlled input with essential functionalities, ensuring a streamlined and type-safe form handling experience.

### Props:
It has same props as [`createBasic`](createBasic) method with additional props:
- **fields** - it is a map of children controls data, created with [`createBasic`](createBasic), `createObject` or [`createArray`](createArray) methods.

For example, for object control data { name: string, surname?: string } fields might look like:

```typescript
fields: {
  name: createBasic({ noValueError: { message: 'required' } }),
  surname: createBasic({}),
}
```
The `createArray` method is fundamental in OptiForm for initializing control data. This method generates a control object tailored for array input types, which is then utilized by [`useOptiForm`](useOptiForm) to create and manage the actual form control. By using `createArray`, developers can efficiently set up a controlled input with essential functionalities, ensuring a streamlined and type-safe form handling experience.

### Props:
It has same props as [`createBasic`](createBasic) method with additional props:
- **childData** - it is a child control data, created with [`createBasic`](createBasic), [`createObject`](createObject) or `createArray` methods.
For example, for array of string it might look like:
```typescript
childData: createBasic({}),
```
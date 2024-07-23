The `useOptiForm` method is the main hook of OptiForm. This hook creates form structure and provides form values, state and methods to control it.

### Generic params:
- **Value** - value type of form;
- **Context** - optional, [`validation context type`](ValidationContext).

### Props:
- **getFieldsData** - a callback that must return a map of top-level control data for fields, created with methods [`createBasic`](createBasic), [`createObject`](createObject) and [`createArray`](createArray) methods.

For example:
```typescript
useOptiForm<{ name: string, ids: number[] }>({
  getFieldsData: {
    name: createBasic({ noValueError: { message: 'error' } }),
    ids: createArray({
      noValueError: { message: 'error' },
      childData: createBasic({ noValueError: { message: 'error' } })
    }),
  }
});
```
- **context** - required if Context type is specified. Otherwise is optional.
- **validationType** - optional, [`FormValidationType`](FormValidationType). By default is `FormValidationType.always`.
- **defaultValue** - optional, [`TControlValue<Value>`](TControlValue), default value for form.
- **value** - optional, [`TControlValue<Value>`](TControlValue), value for form. By default equals defaultValue.

### Return props:
- **value** - [`TControlValue<Value>`](TControlValue), current form value.
- **fields** - map of top level form controls. For example:
```typescript
useOptiForm<{ name: string, ids: number[] }>({
  getFieldsData: {
    name: createBasic({ noValueError: { message: 'error' } }),
    ids: createArray({
      noValueError: { message: 'error' },
      childData: createBasic({ noValueError: { message: 'error' } })
    }),
  }
}).fields; // { name: TControl<string>, ids: TControl<number[]> }
```
- **isValid** - `boolean`, is true if form contains no validation errors.
- **isValidating** - `boolean`, is true if any form control has async validation in progress.
- **isTouched** - `boolean`, is true if any form control was touched.
- **isDirty** - `boolean`, is true if current form value does not equal default form value.
- **applyFlatErrorsList** - (errors: [`TControlExternalErrorFlat`](TControlExternalErrorFlat)[]) => void. Applies error with flat paths.

For example:
```typescript
optiForm.applyFlatErrorsList([
  { path: 'people[2].name', error: { message: 'Name contains forbidden symbols' } }
]);
```
Useful for backend validation.
- **getValidValue** - () => `Promise<Value | null>`. Returns promise that resolves either with form value that fits provided `Value` type and passes all validations, or null, if validation fails. If async validation in progress, will wait until validation finishes. Otherwise will resolve instantly.
- **reset** - (props: [`TResetProps`](TResetProps)) => void. Resets form.

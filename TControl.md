The `TControl<Value>` is a type of control provided by OptiForm.

### Props:
- **name** - `string` a full path to specific control. For example, `someObject.array[13].id`. Useful if for some reason you need to use native HTML forms or for autotests.
- **isDirty** - `boolean` is true if value equals default value, is false otherwise.
- **isValid** - `boolean` is true if this control and all of it's descendants do not contain validation errors.
- **isValidating** - `boolean` is true if this control or any of it's descendants have async validation in progress.
- **error** - [`TControlError`](TControlError) or `null`, contains this control validation error.
The `TControl<Value>` is a type of control provided by OptiForm.

### Common props:
- **name** - `string` a full path to specific control. For example, `someObject.array[13].id`. Useful if for some reason you need to use native HTML forms or for autotests.
- **value** - [`TControlValue<Value>`](TControlValue) - current control value.
- **defaultValue** - [`TControlValue<Value>`](TControlValue) - control default value.
- **isDirty** - `boolean` is true if value equals default value, is false otherwise.
- **isValid** - `boolean` is true if this control and all of it's descendants do not contain validation errors.
- **isValidating** - `boolean` is true if this control or any of it's descendants have async validation in progress.
- **error** - [`TControlError`](TControlError) or `null`, contains this control validation error.
- **isTouched** - `boolean`, whether this control or any of it's descendants were touched.

### Common methods:
- **setValue** - (newValue: [`TControlValue<Value>`](TControlValue)) => void. Call it to set new value to control.
- **onTouch** - () => void. Call it to mark control as touched.
- **reset** - () => void. Call it to revert to default value.

### Additional props for Object controls:
- **fields** - map of children controls. For example, for `TControl<{name: string}>` you can access 'name' child prop by control.fields.name.

### Additional props for Array controls:
- **list** - list of child controls [`TControlArrayItem`](TControlArrayItem). For example, you can access child control at index 4 by control.list[4].control

### Additional methods for Array controls:
- **push** - (...values: Value[number]) => void. Creates new controls with provided values at the end of list.
- **clear** - () => void. Removes all children from list.

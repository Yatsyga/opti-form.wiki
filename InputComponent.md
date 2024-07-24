Creating input components for OptiForm controls is a straightforward and efficient process. With OptiForm, you can focus solely on the UI rendering of your inputs while the library takes care of validation and state management. This streamlined approach allows for a clean separation of concerns, making your form components easier to maintain and extend.

And in many cases provided [`TControl<Value>`](TControl) prop will have all the required data and methods for components. Dive into the sections below to learn how to effortlessly build and integrate input components with OptiForm.

## Examples
Bear in mind that these examples are not designed to look pretty. The goal here is just to provide examples of functional inputs.
### Basic text input
This is the most basic of examples, rendering only text input. Notice that text inputs should use [`useInputValue`](useInputValue) hook.
```typescript
export const TextInput: FC<{ control: TControl<string> }> = ({ control }) => {
  const [value, setValue] = useInputValue(control);

  const onChange = useCallback((event: ChangeEvent<HTMLInputElement>) => 
    setValue(event.currentTarget.value),
    [setValue]
  );

  return <input name={control.name} type='text' value={value ?? ''} onChange={onChange} onBlur={control.onTouch} />
};
```

### Checkbox
```typescript
export const CheckboxInput: FC<{ control: TControl<boolean> }> = ({ control }) => {
  const onChange = useCallback((event: ChangeEvent<HTMLInputElement>) => 
    control.setValue(event.currentTarget.checked),
    [control]
  );

  return <div>
    <input name={control.name} type='checkbox' checked={control.value} onChange={onChange} onBlur={control.onTouch} />
  </div>
};
```

### With error display
```typescript
export const TextInputWithError: FC<{ control: TControl<string> }> = ({ control }) => {
  const [value, setValue] = useInputValue(control);

  const onChange = useCallback((event: ChangeEvent<HTMLInputElement>) => 
    setValue(event.currentTarget.value),
    [setValue]
  );

  return <div>
    {control.error && <div>{control.error.message}</div>}
    <input name={control.name} type='text' value={value ?? ''} onChange={onChange} onBlur={control.onTouch} />
  </div>
};
```

### Object
```typescript
interface IPerson {
  name: string;
  surname: string;
  isAwesome: boolean;
}
export const ObjectInput: FC<{ control: TControl<IPerson> }> = ({ control }) => {
  return <div>
    <TextInputWithError control={control.fields.name} />
    <TextInputWithError control={control.fields.surname} />
    <CheckboxInput control={control.fields.isAwesome} />
  </div>
};
```

Due to the fact that all that this component does is just render inputs, you will be able to reuse it anywhere for rendering IPerson, no matter the validation logic, form structure or it's position within the form.

### Array
```typescript
interface IPerson {
  name: string;
  surname: string;
  isAwesome: boolean;
}
export const ArrayInput: FC<{ control: TControl<IPerson[]> }> = ({ control }) => {
  return <div>
    {control.list.map((item) =>
      <div key={item.id}>
        <ObjectInput control={item.control} />
        <button onClick={item.delete}>Delete</button>
      </div>
    )}
    <button onClick={() => control.push(undefined)}>Add</button>
  </div>
};
```
Same as for object, you can reuse this component for any TControl<IPerson[]>
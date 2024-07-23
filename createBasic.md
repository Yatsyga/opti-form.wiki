The `createBasic` method is fundamental in OptiForm for initializing control data. This method generates a control object tailored for basic input types, which is then utilized by [`useOptiForm`](useOptiForm) to create and manage the actual form control. By using `createBasic`, developers can efficiently set up a controlled input with essential functionalities, ensuring a streamlined and type-safe form handling experience.

### Props:
- **noValueError** - it is [`TControlError`](TControlError) for required value or undefined for optional value. This is an error to be set on control if value is not set.
- **usesContext** - an optional `boolean`. If it is true, than [`validation context`](ValidationContext) will be provided to [`validate`](ValidationCallback) callback.
- **validate** - optional [validation callback](ValidationCallback).
- **validationDebounceMs** - optional milliseconds value for how long to debounce start of [validation](ValidationCallback)
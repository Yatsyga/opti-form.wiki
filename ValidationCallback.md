A validation callback that is called on value change. Is also called on [`validation context`](ValidationContext) change if in control data property `usesContext` was set as `true`.

If value === `undefined` and `noValueError` was specified, then provided `noValueError` will be set on control as error, and validation callback will not be called.

### Arguments:
1. **value** - [`TControlValue<Value>`](TControlValue);
2. **context** - if `usesContext === true` it is [`validation context`](ValidationContext), otherwise it is inferred as `never`

### Expected return type is one of those:
1. [TControlError](TControlError);
2. Promise<[TControlError](TControlError) | null> - in this case flag [`isValidating`](isValidating) will be set on control until promise is resolved;
3. null - this means that control has passed validation.


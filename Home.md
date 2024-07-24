Welcome to the opti-form wiki!

`OptiForm` is a React library that provides form management solutions, ensuring an immutable data structure for your forms. Designed with performance, strong TypeScript integration, and simplicity in mind, `OptiForm` creates an immutable data tree based on the provided types. Each leaf and branch of the form data includes methods to update its value, generating a new tree structure where only the modified nodes are updated.

To install `OptiForm`, use npm or yarn:

```bash
npm install opti-form
# or
yarn add opti-form
```

To create and use form, use hook [`useOptiForm`](useOptiForm).

`OptiForm` provides only form logic, to actually render input you need to [create components](InputComponent) for that.
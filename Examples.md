# Examples

Explore how igniteTest simplifies testing for Redux, XState, and MobX.

---

### Redux Example

#### Isolated Test
```typescript
igniteTest({
  component: MyLoginForm,
  stateHandlers: loginReducer, // Redux reducer
  tests: [
    {
      it: 'Should validate initial state',
      state: { isSubmitting: false, error: null },
      assert: ({ state, root }) => {
        expect(state.isSubmitting).toBe(false);
        expect(root.querySelector('.form')).toBeVisible();
      },
    },
  ],
});
```

#### E2E Test
```typescript
igniteTest({
  component: MyLoginForm,
  stateHandlers: loginReducer, // Redux reducer
  e2e: true, // default is false
  tests: [
    {
      it: 'Should validate initial state',
      state: { isSubmitting: false, error: null },
      assert: ({ state, root }) => {
        expect(state.isSubmitting).toBe(false);
        expect(root.querySelector('.form')).toBeVisible();
      },
    },
    {
      it: 'Should validate pending state after SUBMIT',
      actions: [submit()],
      pending: ({ state, root }) => {
        expect(state.isSubmitting).toBe(true);
      },
    },
    {
      it: 'Should validate resolve state after SUCCESS',
      resolve: ({ state, root }) => {
        expect(state.matches('success')).toBe(true);
        expect(root.querySelector('.success-message')).toHaveTextContent('Login Successful!');
      },
    },
  ],
});
```

### XState Example
#### Isolated Test
```typescript
igniteTest({
  component: MyLoginForm,
  stateHandlers: loginMachine, // XState state machine
  tests: [
    {
      it: 'Should validate initial idle state',
      state: 'idle', // Set the initial state
      assert: ({ state, root }) => {
        expect(state.matches('idle')).toBe(true);
        expect(root.querySelector('.form')).toBeVisible();
      },
    },
  ],
});
```
#### E2E Test
```typescript
igniteTest({
  component: MyLoginForm,
  stateHandlers: loginMachine, // XState state machine
  e2e: true, // default is false
  tests: [
    {
      it: 'Should validate initial idle state',
      state: 'idle', // Set the initial state
      assert: ({ state, root }) => {
        expect(state.matches('idle')).toBe(true);
        expect(root.querySelector('.form')).toBeVisible();
      },
    },
    {
      it: 'Should validate pending state after SUBMIT',
      actions: [{ type: 'SUBMIT' }],
      pending: ({ state, root }) => {
        expect(state.matches('submitting')).toBe(true);
        expect(root.querySelector('.spinner')).toBeVisible();
      },
    },
    {
      it: 'Should validate resolve state after SUCCESS',
      resolve: ({ state, root }) => {
        expect(state.matches('success')).toBe(true);
        expect(root.querySelector('.success-message')).toHaveTextContent('Login Successful!');
      },
    },
  ],
});
```

### MobX Example
#### Isolated Test
```typescript
igniteTest({
  component: MyLoginForm,
  stateHandlers: loginStore, // MobX observable
  tests: [
    {
      it: 'Should validate initial state',
      state: { isSubmitting: false, error: null },
      assert: ({ state, root }) => {
        expect(state.isSubmitting).toBe(false);
        expect(root.querySelector('.form')).toBeVisible();
      },
    },
  ],
});
```
#### E2E Test
```typescript
igniteTest({
  component: MyLoginForm,
  stateHandlers: loginStore, // MobX observable
  e2e: true, // default is false
  tests: [
    {
      it: 'Should validate initial state',
      state: { isSubmitting: false, error: null },
      assert: ({ state, root }) => {
        expect(state.isSubmitting).toBe(false);
        expect(root.querySelector('.form')).toBeVisible();
      },
    },
    {
      it: 'Should validate pending state after submit',
      actions: [{ type: 'submit' }],
      pending: ({ state, root }) => {
        expect(state.isSubmitting).toBe(true);
        expect(root.querySelector('.spinner')).toBeVisible();
      },
    },
    {
      it: 'Should validate resolve state after success',
      resolve: ({ state, root }) => {
        expect(state.isSubmitting).toBe(false);
        expect(root.querySelector('.success-message')).toHaveTextContent('Login Successful!');
      },
    },
  ],
});
```

### Key Takeaways
1. Consistency:
The test syntax is nearly identical across Redux, XState, and MobX, reducing the learning curve and improving productivity.

2. Flexibility:
You can choose isolated tests with state for self-contained validation or E2E tests for natural state progression.

3. Unified API:
Core properties like state, assert, pending, resolve, and reject make the testing workflow intuitive and reliable.
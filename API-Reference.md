# igniteTest API Reference

igniteTest provides a unified API for testing Redux, XState, and MobX.

---

### Core API Properties

#### `state`
- **Description**: Explicitly set the starting state for isolated tests.
- **Example**:
```typescript
state: { isSubmitting: false, error: null }
```

#### `assert`
- **Description**: Validate the current state.
- **Example**:
```typescript
assert: ({ state, root }) => {
  expect(state.isSubmitting).toBe(false);
  expect(root.querySelector('.form')).toBeVisible();
}
```

#### `pending`
- **Description**: Validate intermediate state for asynchronous actions.
- **Example**:
```typescript
pending: ({ state, root }) => {
  expect(state.isSubmitting).toBe(true);
  expect(root.querySelector('.spinner')).toBeVisible();
}
```

#### `resolve`
- **Description**: Validate success state for asynchronous actions.
- **Example**:
```typescript
resolve: ({ state, root }) => {
  expect(state.isSubmitting).toBe(false);
  expect(root.querySelector('.success-message')).toHaveTextContent('Login Successful!');
}

```

#### `reject`
- **Description**: Validate failure state for asynchronous actions.
- **Example**:
```typescript
reject: ({ state, root }) => {
  expect(state.isSubmitting).toBe(false);
  expect(state.error).toBe('Login Failed');
}
```
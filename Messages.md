Contains all information about the current account.

The module `x25/Messages` has: 
- `<LoadingMessage />`
- `<ErrorMessage />` 
- `<LargeErrorMessage />`

## `<LoadingMessage />`

```jsx
type LoadingMessagePropTypes = {
  className? : string;
  message? : string;
  sm?: bool;
};
```

## `<LargeErrorMessage />`, `<ErrorMessage />`

```jsx
type ErrorMessageProps = {
  message: string;
  details?: string;
  itemNotFound?: boolean;

  onRetry?: () => void;
};
```
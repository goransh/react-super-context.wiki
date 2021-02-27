The `interceptors` feature has been deprecated in version 0.2.1 and will be removed in, or before, version 1.0.0. This was done because the feature was a bit more complex than it had to be and only served one simple use case. The goal of this library is to simplify contexts and this feature didn't fit that goal.

## Replacement

The `memoInterceptor` has been implemented as a [a hook instead](https://www.npmjs.com/package/react-use-auto-memo). Install this package and replace code as follows:

### Old implementation
```ts
createSuperContext(
  () => {
    ... 
    return { todoItems, addTodoItem, removeTodoItem };
  },
  {
     interceptors: [memoInterceptor]
  }
)
```

### New implementation
```ts
createSuperContext(() => {
    ... 
    return useAutoMemo({ todoItems, addTodoItem, removeTodoItem });
})
```
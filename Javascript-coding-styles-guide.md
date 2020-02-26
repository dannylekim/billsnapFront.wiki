### **Javascript**  styles guide
**We follow es6 up to 2019 version. Devs have the freedom to use whichever syntax but must respect the following rules**

**1. ASYNC/AWAIT**
When we make promise call (http requests), it is preffered to do async/await to avoid callback hells

```js
   // instead of
   getBill(123).then((value) => {
     // do something
   });

   // Do this
   const value = await getBill(123);
```

https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/async_function

Additionally, all async/await calls should be wrapped in `try/catch` to error handling

```js
try {
  const value = await somePromiseFunction(...);
  
  // Usually in http requests, we should check the http status do different actions based on result
  const response = await someHTTPFunction(...);
  if (response.status === 200) {
     // ok
  }
} catch (error) {
  // do something with error
}
```

**2. Nullable values**

//todo


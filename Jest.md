[Jest](https://jestjs.io/)

# [Testing Asynchronous Code](https://jestjs.io/docs/asynchronous)

```js
it('Test .rejects .toThrow()', async () => {
  await expect(async () => {
    await test();
  }).rejects.toThrow();
});
```
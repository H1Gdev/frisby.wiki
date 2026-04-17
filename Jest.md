[Jest](https://jestjs.io/)

# Test Code

## [Testing Asynchronous Code](https://jestjs.io/docs/asynchronous)

```js
it('Test resolves.not.toThrow()', async () => {
  await expect(async function() {
    await test();
  }()).resolves.not.toThrow();
});

it('Test .rejects.toThrow()', async () => {
  await expect(async () => {
    await test();
  }).rejects.toThrow();
});
```

# Test Result

## Report

- [--reporters](https://jestjs.io/docs/cli#--reporters)
- [Reporter options](https://jestjs.io/docs/configuration#reporters-arraymodulename--modulename-options)

### jest-junit

```sh
npm install --save-dev jest-junit
```

```json
  "jest": {
    "reporters": [
      "default",
      "jest-junit"
    ]
  },
  "jest-junit": {
    "outputDirectory": "<rootDir>/reports",
    "outputName": "results.xml"
  }
```

## Coverage

```sh
npm test -- --coverage
```

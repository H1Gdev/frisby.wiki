# [Jest](https://jestjs.io/)

- [![Latest](https://img.shields.io/npm/v/jest)](https://www.npmjs.com/package/jest)
  [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/jestjs/jest)

## Test Code

### [Testing Asynchronous Code](https://jestjs.io/docs/asynchronous)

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

### Repeat N times

```js
it.each([...Array(3).keys()])('%i times', (n) => {
  // Test.
});
```

### test if

```js
const testif = condition => condition ? test : test.skip;
const itif = condition => condition ? it : it.skip;

itif(true)('test', () => {
  // Test.
});

itif(false)('skip test', () => {
  // Test.
});
```
- cannot be used with `test.each`...

## Test Result

### Report

- [--reporters](https://jestjs.io/docs/cli#--reporters)
- [Reporter options](https://jestjs.io/docs/configuration#reporters-arraymodulename--modulename-options)

#### jest-html-reporters

- [![Latest](https://img.shields.io/npm/v/jest-html-reporters)](https://www.npmjs.com/package/jest-html-reporters)
  [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/Hazyzh/jest-html-reporters)

```sh
npm install jest-html-reporters --save-dev
```

```json
  "jest": {
    "reporters": [
      "default",
      [
        "jest-html-reporters",
        {
          "publicPath": "./html-report",
          "filename": "index.html",
          "openReport": true
        }
      ]
    ]
  },
```

#### jest-junit

- [![Latest](https://img.shields.io/npm/v/jest-junit)](https://www.npmjs.com/package/jest-junit)
  [![GitHub](https://img.shields.io/badge/-GitHub-181717.svg?logo=github)](https://github.com/jest-community/jest-junit)

```sh
npm install jest-junit --save-dev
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

### Coverage

```sh
npm test -- --coverage
```



1. jest
2.supertest
3. "@types/jest": "^29.5.12",

## 

init the config

- npx ts-jest config:init


update the config

`/** @type {import('ts-jest').JestConfigWithTsJest} */
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  testMatch: ["**/**/*.test.ts"],
  verbose: true,
  forceExit: true,
  // clearMocks: true
};`

-- https://kulshekhar.github.io/ts-jest/docs/getting-started/installation/


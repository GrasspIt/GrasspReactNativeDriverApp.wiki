This app uses Jest with React Native Testing Library for unit and integration tests. It also utilizes snapshot testing.

## Packages

[Jest](https://jestjs.io/) is a widely used JavaScript unit testing framework that is compatible with TypeScript and React.

[Jest Expo](https://docs.expo.io/guides/testing-with-jest/) is a Jest preset that mocks out the native side of the Expo SDK and handles some of the configuration.

[React Native Testing Library](https://testing-library.com/docs/react-native-testing-library/intro/) is a solution for testing React Native components. It provides light utility functions on top of [React Test Renderer](https://reactjs.org/docs/test-renderer.html).

[Redux Mock Store](https://redux.js.org/recipes/writing-tests) creates a mock Redux store for async action creators using Redux Thunk or other middleware.

[Jest Fetch Mock](https://www.npmjs.com/package/jest-fetch-mock) mocks fetch requests to the API.

## Configuration

In the root folder, there is a `jest` folder with a `setup` file. This file contains the necessary configuration for [React Navigation](https://reactnavigation.org/docs/testing/).

`package.json` contains additional jest configuration including `transformIgnorePatterns`.

## Snapshot Testing

[Snapshot testing](https://jestjs.io/docs/en/snapshot-testing#) renders a UI component, takes a snapshot, then compares it to a reference snapshot file stored alongside the test. The test will fail if the two snapshots do not match.

Snapshots are best used for presentational components that are not often changed.

## Testing Redux

Read more about writing tests for Redux [here](https://redux.js.org/recipes/writing-tests).

### Connected Components

The `jest` folder contains a `renderWithRedux` file, which is a custom render function used to test components which are connected to the Redux store a.k.a. those in the `screens` folder.




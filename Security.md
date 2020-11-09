app.config.ts contains the api url and other environment variables that are added to .gitignore (https://docs.expo.io/workflow/configuration/#app-config)

environment.tsx

Google maps api key

[Release channels](https://docs.expo.io/distribution/release-channels/) determine whether the staging or production api will be used with the app.

[expo-secure-store](https://docs.expo.io/versions/latest/sdk/securestore/) encrypts and stores key-value pairs locally. This app uses SecureStore for the auth token.
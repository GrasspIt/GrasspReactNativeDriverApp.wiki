[app.config.ts](https://docs.expo.io/workflow/configuration/#app-config) contains the api url and other environment variables that are added to .gitignore 

The [environment.tsx](https://alxmrtnz.com/thoughts/2019/03/12/environment-variables-and-workflow-in-expo.html) file is used for determining the api url to use in different environments.

The [.extra](https://docs.expo.io/guides/environment-variables/#using-app-manifest--extra) property in the app manifest is used to store the api url as well as the Google Maps api key.

[Release channels](https://docs.expo.io/distribution/release-channels/) determine whether the staging or production api will be used with the app.

[expo-secure-store](https://docs.expo.io/versions/latest/sdk/securestore/) encrypts and stores key-value pairs locally. This app uses SecureStore for the auth token.
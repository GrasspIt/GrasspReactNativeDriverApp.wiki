The package [expo-secure-store](https://docs.expo.io/versions/latest/sdk/securestore/) encrypts and stores key-value pairs locally. This app uses SecureStore for the auth token from Grassp API.

The [app.config.ts](https://docs.expo.io/workflow/configuration/#app-config) file allows dynamic configuration in addition to the usual app.json file. It contains sensitive environment variables and is added to .gitignore. If anything changes in the app configuration, a new build of the app is required.

The [environment.tsx](https://alxmrtnz.com/thoughts/2019/03/12/environment-variables-and-workflow-in-expo.html) file is used for determining the api url to use in different environments. (i.e. development, staging, or production)

The [.extra](https://docs.expo.io/guides/environment-variables/#using-app-manifest--extra) property in the app manifest is used to store the api url as well as the Google Maps API key. Use of this API key is restricted to the Grassp App identifier as added security.

[Release channels](https://docs.expo.io/distribution/release-channels/) determine whether the staging or production api will be used with the app. The release channel is set anytime the app is built or published.


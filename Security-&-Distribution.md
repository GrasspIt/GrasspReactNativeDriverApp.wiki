## Security

The package [expo-secure-store](https://docs.expo.io/versions/latest/sdk/securestore/) encrypts and stores key-value pairs locally. This app uses SecureStore for the auth token from Grassp API.

The [environment.tsx](https://alxmrtnz.com/thoughts/2019/03/12/environment-variables-and-workflow-in-expo.html) file is used for determining the api url to use in different environments. (i.e. development, staging, or production)

Use of the Google Maps API key is restricted to the Grassp App identifier as added security.

## Distribution

[Release channels](https://docs.expo.io/distribution/release-channels/) determine whether the staging or production api will be used with the app. The release channel is set anytime the app is built or published.

App [builds](https://docs.expo.io/distribution/building-standalone-apps/) are managed through Expo for both Android and iOS.

To do a production build for Android, run `expo build:android --release-channel prod` and follow the prompts. When the build is complete, download the APK file.

For iOS, run `expo build:iOS --release-channel prod` and follow the prompts using the AppleID login information. When the build is complete, download the IPA file.

To use the staging API instead, replace `prod` with `staging` in the above commands.

To [publish](https://docs.expo.io/workflow/publishing/) changes after the initial build for both Android and iOS, run `expo publish --release-channel prod`. Installed apps should receive [over-the-air updates](https://docs.expo.io/bare/updating-your-app/) through Expo.

The Grassp Driver App is distributed through [AppHost](https://appho.st/#/), which is a third-party SaaS website providing free hosting and distribution for enterprise apps.

Upload the APK and IPA files to generate a single link for both Android and iOS. The software detects the device's operating system and provides platform-specific instructions for downloading the app.
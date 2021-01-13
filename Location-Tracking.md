[Background location tracking](https://docs.expo.io/versions/latest/sdk/location/#background-location-methods) is handled on the DashboardScreen.

If permissions are granted by the user and the driver is logged in and on-call, updates are sent to the api every 400 meters or .25 miles.

When in the foreground, a bar is displayed on the top of the device indicating that the app is actively tracking the driver's location.

Because it drains battery life in the foreground, the app will become backgrounded after a few minutes of disuse. When the app becomes backgrounded, location updates are batched every 5 minutes.

Because it is a background task, the function that sets the location is defined in the [TaskManager](https://docs.expo.io/versions/latest/sdk/task-manager/), called in the global scope of the app.
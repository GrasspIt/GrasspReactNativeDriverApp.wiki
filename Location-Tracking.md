[Background location tracking](https://docs.expo.io/versions/latest/sdk/location/#background-location-methods) is handled on the DashboardScreen.

If permissions are granted by the user and the driver is on-call, then updates are sent every 300 meters or every 60 seconds.

Location tracking continues as long as the driver is on-call.

Because it is a background task, the function that sets the location is defined in the [TaskManager](https://docs.expo.io/versions/latest/sdk/task-manager/), called in the global scope of the app.
[Push notifications](https://docs.expo.io/push-notifications/overview/) are handled in the **DashboardScreen** in this app.

If the driver grants permissions to send push notifications, Expo generates a [push token](https://docs.expo.io/push-notifications/push-notifications-setup/) for the user's device.

This push token is sent to the Grassp API. The token is then used to send push notifications through the [Expo API](https://docs.expo.io/push-notifications/sending-notifications/) to the user's device.

The driver will receive a push notification for each new order.

If the the driver presses the notification, a [notificationListener](https://docs.expo.io/versions/latest/sdk/notifications/#listening-to-notification-events) is triggered and navigates to the **OrderListScreen** to view all current orders.


This app uses [react-navigation](https://reactnavigation.org/) for navigating between screens. The navigation folder holds all files associated with navigating:

The **NavigationContainer** wraps the app's navigation in App.jsx. The navigationRef is also initiated here, creating a ref to the navigators, so that navigation may be handled anywhere in the app. Including Redux action creators. [Learn more](https://reactnavigation.org/docs/navigating-without-navigation-prop/)

**AuthNavigator** handles login. It handles auto-login if there is a valid token stored. It then conditionally renders either the login screen or the drawer navigator if there is a logged in user. Learn more about [authentication flows](https://docs.expo.io/versions/latest/sdk/splash-screen/)

**DrawerNavigator** contains the three main stack navigators in the app: Dashboard, Orders, and Routing. It also has the Logout button. The drawer also conditionally contains a **DSPRScreen** if the user has more than one DSPR Driver. The drawer may be opened or closed by swiping from the left or by pressing the hamburger menu in the header.

**DashboardNavigator** is a stack navigator containing the **DashboardScreen**.

**OrderListNavigator** is a stack navigator containing the **OrderListScreen**, from which the user may navigate to the **OrderDetails** screen, and from there to the **ManageNotesScreen**.

**RoutingNavigator** is a stack navigator containing the **RoutingScreen**, from which the user may navigate to the **OrderDetails** screen, and from there to the **ManageNotesScreen**.
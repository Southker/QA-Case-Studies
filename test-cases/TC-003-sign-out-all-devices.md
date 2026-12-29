# TC-003: "Sign out of all devices" ends other sessions after a password change

**Module:** Settings / Account;
**Type:** Security, session management;
**Priority:** High

## Objective
Verify that choosing "Sign out of all devices" after changing the
password logs the user out on other browsers and devices.

## Preconditions
- The user has a registered account and knows the current password
- A second browser or device is available

## Steps
1. Log in on the first browser.
2. Log in to the same account on a second browser or device.
3. On the first browser, go to **Settings > Account**.
4. Click **Update password**.
5. Enter the old password, new password and confirm password.
6. Click **Save**.
7. In the popup, click **Sign out of all devices**.
8. On the second browser or device, refresh the page or open another
   page that requires login.

## Expected result
- The user is logged out on all devices.
- The second browser or device is redirected to the login page and
  cannot access the account with the old session.
- Logging in with the old password fails, and the new password works.

## Actual result
-

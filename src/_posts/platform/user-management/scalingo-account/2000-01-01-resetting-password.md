---
title: Resetting Your Scalingo Account Password
nav: Resetting Your Password
modified_at: 2026-12-18 00:00:00
index: 40
---


Changing or resetting your password signs you out of the dashboard in other
browsers. It may take about five minutes for those browsers to lose access.

If you think someone may have accessed your account, follow the
[steps for a suspected account compromise][suspected-compromise] to secure it.

## Changing your Scalingo Account Password

To update your Scalingo Account password:

1. From your web browser, navigate to your [account dashboard][dashboard]
2. In the **User Settings** submenu, click **Authentication**
3. Locate the **Change password** form
4. Fill the fields with your current password, and with the new one
5. Validate by clicking the **Update password** button

{% note %}
If your account was created using GitHub Single Sign On, you cannot set a
password via this procedure, as no current password exists.\\
Instead, sign out and use the [forgotten password](#forgotten-password)
procedure with your GitHub associated e-mail.
{% endnote %}

## Forgotten Password

If you have forgotten the password for your Scalingo account, you can reset it
via the following procedure:

1. From the [sign in][sign-in] page, click the **Forgotten password** link or
   click [here][reset-password]
2. Enter the e-mail address linked to your Scalingo account
3. The platform sends you an e-mail with a password reset link
4. Follow the instructions in the e-mail to set your new password


[dashboard]: https://dashboard.scalingo.com/account
[sign-in]: https://auth.scalingo.com/users/sign_in
[reset-password]: https://auth.scalingo.com/users/password/new
[suspected-compromise]: {% post_url platform/user-management/scalingo-account/2000-01-01-securing %}#handling-suspected-account-compromise

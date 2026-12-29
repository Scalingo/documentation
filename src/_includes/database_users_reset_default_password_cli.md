### Resetting the Protected User's Password

#### Using the Command Line

1. Make sure you have correctly [set up the Scalingo command line tool][cli]
2. From the command line, run the following command to reset the protected user's password:
   ```bash
   {{ include.command }}
   ```
3. Confirm the operation

{% note %}
When resetting the protected user's password, the platform automatically:
- Restarts the addon if necessary (only for Redis and Valkey, other addons do not require
  a restart)
- Updates the corresponding environment variable with the new password.
- Restarts the application, so that the new environment variable is injected in your
  application.
{% endnote %}

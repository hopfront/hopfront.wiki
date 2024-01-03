# Instance Configuration

## Admin Role

Activate the admin role in HopFront to restrict access to sensitive actions.

There are two methods to enable admin role : 
1. **Via HopFront Settings**: You will be prompted to create a new admin password.
2. **Using Environment Variable**: Set a password directly by specifying the HOPFRONT_ADMIN_PASSWORD environment variable.

**Environment Variable Prioritization**: The use of the HOPFRONT_ADMIN_PASSWORD environment variable takes precedence over local HopFront configurations. Once you begin using this environment variable, any previously set local admin role configurations and passwords will be overridden and erased.

**Password Reset Tip:** This feature can be used to reset your password if you lose your local access. Assigning a value to the HOPFRONT_ADMIN_PASSWORD environment variable will clear the local settings. Afterwards, you can remove the environment variable to initiate a new local configuration.

**Admin mode - restricted features list** : 
* Access and modify HopFront's settings;
* Create, modify, or delete dashboards;
* Create, modify, or delete custom API operations and foreign keys;
* Disable the admin role.
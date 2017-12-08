# List Roles and Users

- ***Function Name:*** `list_roles_users_func`
- ***Arguments:***
  - There are no arguments for this plugin function

This plugin should return a list of awsume-able profile names that the plugin as a whole extends to Awsume. The purpose of this plugin is to add any plugin-specific profiles to the autocomplete. Make sure that what you return is a list, even if the plugin is only adding one profile. This plugin should return profile names as strings, and not the profiles themselves.

``` python
import argparse
from yapsy import IPlugin
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def list_roles_profiles_func(self):
        profiles = ['my-dev-profile', 'my-prod-profile']
        return profiles
```

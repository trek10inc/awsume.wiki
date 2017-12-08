# Get Config Profile

- ***Function Name:*** `get_config_profile_func`
- ***Arguments:***
  - `configProfileList` What was returned from `get_config_profile_list_func`
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers

This function returns the config profile that will be used in assuming the role or setting the session. This could be either a role profile with a `role_arn` and a `source_profile`, or it could just be a user profile without those attributes. AWSume will call each registered function until it is able to find a config profile. If the default function returns a config profile, the plugin function will not be called. For any case in which your plugin function doesn't find a config profile to return, always return an empty `OrderedDict()` for best compatibility.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def get_config_profile_func(self,
                                configFilePath,
                                commandLineArguments,
                                out_data):

        profile = OrderedDict([('__name__', 'my-profile'),
                               ('mfa_serial', 'arn:aws:iam::ACCOUNT_ID:mfa/Name'),
                               ('region', 'us-east-1')])
        return profile
```


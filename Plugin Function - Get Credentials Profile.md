# Get Credentials Profile

- ***Function Name:*** `get_credentials_profile_func`
- ***Arguments:***
  - `credentialsProfileList` What was returned from `get_config_profile_list_func`
  - `configProfile` What was returned from `get_config_profile_func`
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers
  - `credentialsFilePath` The path to the credentials file

This function returns the credentials profile that will be used in assuming the role or setting the session. This is the profile that contains the `aws_access_key_id` and the `aws_secret_access_key`. AWSume will call each registered function until it is able to find a credentials profile. If the default function returns a credentials profile, the plugin function will not be called. For any case in which your plugin function doesn't find a credentials profile to return, always return an empty `OrderedDict()` for best compatibility.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def get_credentials_profile_func(self,
                                     credentialsProfiles,
                                     configProfile,
                                     commandLineArguments,
                                     out_data,
                                     configFilePath):
        profile = OrderedDict([('__name__', 'my-source'),
                               ('aws_access_key_id', 'SOMEACCESSKEYID'),
                               ('aws_secret_access_key', 'SOMESECRETACCESSKEY')])
        return profile
```


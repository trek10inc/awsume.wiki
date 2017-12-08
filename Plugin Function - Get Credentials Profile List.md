# Get Credentials Profile List

- ***Function Name:*** `get_credentials_profile_list_func`
- ***Arguments:***
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers
  - `credentialsFilePath` The path to the credentials file

This function returns a list of all credentials profiles in the format of an `OrderedDict`. The format to return is the format that Python's *ConfigParser* library returns when it reads an INI file. The OrderedDict contains a list of tuples. Each tuple consists of the profile name and then an OrderedDict of the profile itself. The list of profiles would be constructed similarly to the `get_config_profile_list_func` function.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def get_credentials_profile_list_func(self,
                                          commandLineArguments,
                                          out_data,
                                          configFilePath):
        profile = OrderedDict([('__name__', 'my-source'),
                               ('aws_access_key_id', 'SOMEACCESSKEYID'),
                               ('aws_secret_access_key', 'SOMESECRETACCESSKEY')])
        profiles = OrderedDict()
        profiles['my-source'] = profile
        return profiles
```


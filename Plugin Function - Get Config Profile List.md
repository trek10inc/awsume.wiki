# Get Config Profile List

- ***Function Name:*** `get_config_profile_list_func`
- ***Arguments:***
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers
  - `configFilePath` The path to the config file.

This function should return a list of all config profiles in the format of an `OrderedDict`. The format to return is the format that Python's *ConfigParser* library returns when it reads an INI file. The OrderedDict contains a list of tuples. Each tuple consists of the profile name and then an OrderedDict of the profile itself. Each profile looks something like this:

``` python
OrderedDict([
              ('__name__', 'the-profile-name'),
              ('some_key', 'some_value')
            ])
```

The return value as a whole would look something like this:

``` python
OrderedDict([
              ('profile1', profile1),
              ('profile2', profile2)
            ])
```

The function's return value will be added to the default's return values, so that AWSume is just looking through a bigger list of profiles.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def get_config_profile_list_func(self,
                                     commandLineArguments,
                                     out_data,
                                     configFilePath):
        profile = OrderedDict([('__name__', 'my-profile'),
                               ('mfa_serial', 'arn:aws:iam::ACCOUNT_ID:mfa/Name'),
                               ('region', 'us-east-1')])
        profiles = OrderedDict()
        profiles['my-profile'] = profile
        return profiles
```

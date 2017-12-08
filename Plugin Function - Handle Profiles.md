# Handle Profiles

- ***Function Name:*** `handle_profiles_func`
- ***Arguments:***
  - `configProfile` What was returned from `get_config_profile_func`
  - `credentialsProfile` What was returned from `get_credentials_profile_func`
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers

This function handles any special cases that need to be handled for any given profiles. For instance, the default function validates these profiles to make sure they'll work. This function does not return anything.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def handle_profiles_func(self,
                             configProfile,
                             credentialsProfile,
                             commandLineArguments,
                             out_data):
        if configProfile is special and credentialsProfile is special:
            do_something_special()
```


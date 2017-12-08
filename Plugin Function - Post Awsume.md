# Post AWSume

- ***Function Name:*** `post_awsume_func`
- ***Arguments:***
  - `configProfileList` What was returned from `get_config_profile_list_func`
  - `credentialsProfileList` What was returned from `get_config_profile_list_func`
  - `configSection` What was returned from `get_config_profile_func`
  - `credentialsSection` What was returned from `get_credentials_profile_func`
  - `sessionToUse` The session that will be sent into the environment variables
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers

This function is used to handle anything you may need to handle after AWSume runs.

- Note: Since this is still in the Python space of AWSume, actual environment variables have not been set. Refer to the [Plugins](#) wiki page for details on sending data to the shell wrappers.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def post_awsume_func(configProfileList,
                         credentialsProfileList,.
                         configSection,
                         credentialsSection,
                         userSession,
                         roleSession,
                         arguments,
                         out_data):
        print("Congrats! You've finished running AWSume!", file=sys.stderr)
    return roleSession
```

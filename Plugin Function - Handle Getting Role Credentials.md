# Handle Getting Role Credentials

- ***Function Name:*** `handle_getting_role_func`
- ***Arguments:***
  - `configProfile` What was returned from `get_config_profile_func`
  - `credentialsProfile` What was returned from `get_credentials_profile_func`
  - `userSession` What was returned from the `get_user_session
  - `roleSession` The session returned from the previous `handle_getting_role_func` call
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers

This function handles the actual `assume_role` call to AWS that gets the role credentials. It should verify that the configSection is actually a role with `awsumepy.is_role_profile(configSection)`. If it is not a role, then it should return `None`. This returns those credentidals that will be used in assuming the role. This function will run with the state of the previous `handle_getting_role_func`. In any case in which your implementation doesn't have credentials to give, instead of returning `None`, you should return the previous `roleSession` credentials.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def handle_getting_role_credentials_func(configSection,
                                             credentialsSection,
                                             userSession,
                                             roleSession,
                                             arguments,
                                             out_data):
        if not awsumepy.is_role_profile(configSection):
            return None
        roleSession = make_custom_aws_call( ... )
        #if the call didn't return anything, return the previous state
        if not roleSession:
            return roleSession
        # format the session into an object that is compatible with AWSume
        roleSession = awsumepy.create_awsume_session(roleSession, configSection)
    return roleSession
```


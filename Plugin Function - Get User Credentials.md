# Get User Credentials

- ***Function Name:*** `get_user_credentials_func`
- ***Arguments:***
  - `configProfile` What was returned from `get_config_profile_func`
  - `credentialsProfile` What was returned from `get_credentials_profile_func`
  - `userSession` The session returned from the previous `get_user_credentials_func` call
  - `cachePath` The path that AWSume will write the cache'd credentials to
  - `arguments` What was returned from `add_arguments_func`
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers

This function handles the actual `get_session_token` call to AWS to get the user/source profile credentials. This function returns those credentials that will be used in assuming the role or setting the session. This function will run with the state of the previous `get_user_credentials_func` function. In any case in which your implementation doesn't have credentials to give, instead of returning `None`, you should return the previous `userSession` credentials.

``` python
from yapsy import IPlugin
from collections import OrderedDict
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def get_user_credentials_func(configSection,
                                  credentialsSection,
                                  userSession,
                                  cachePath,
                                  arguments,
                                  out_data):
        session = make_custom_aws_call( ... )
        if not session:
            return userSession #if the call didn't return anything, return the previous state
        # format the session into an object that is compatible with AWSume
        userSession = awsumepy.create_awsume_session(session, configSection)
    return session
```

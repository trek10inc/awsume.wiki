## add_arguments

This function is where you add arguments to AWSume.

- Parameters
  - `argument_parser` : An ArgParse argument parser
- Returns
  - the `argument_parser` after you've called `add_argument` on it

To add an argument, call:

``` python
argument_parser.add_argument('--special-flag',
                             action='store_true',
                             default=False,
                             dest='specialFlag',
                             help='Trigger the special flag')
```

Then, in other plugin functions, you can access that argument like this:

``` python
if args.specialFlag:
  pass
```

You can view the arguments AWSume adds with `awsume -h`.

---

## pre_awsume

This is where AWSume will execute anything that needs to be handled before it starts running.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the command-line arguments
- This function doesn't return anything.

---

## get_aws_profiles

This function is called to collect the aws profiles.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `config_file_path` : the path to the config file
  - `credentials_file_path` : the path to the credentials file
- Returns
  - a dict of the aws profiles in this format:
    ``` python
    {
      'client':{
        'aws_access_key_id':'EXAMPLE',
        'aws_secret_access_key':'EXAMPLE',
        'mfa_serial':'EXAMPLE'
      },
      'client-dev':{
        'role_arn':'EXAMPLE',
        'source_profile':'client',
        'mfa_serial':'EXAMPLE'
      },
      'client-role':{
        'role_arn':'EXAMPLE',
        'source_profile':'client',
        'mfa_serial':'EXAMPLE'
      }
    }
    ```

As you can see, the contents of the `~/.aws/config` profile are combined with the contents of the `~/.aws/credentials` profile, into the same dict.

---

## get_aws_profiles_callback

This function is called after all aws profiles have been collected.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
- This function doesn't return anything.

---

## get_user_session

This function makes the `get-session-token` api call to get user session credentials.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
  - `cache_path` : the path to the aws cli cache directory
  - `user_session` : the user session from the previously called `get_user_session` function call
- Returns
  - the session credentials from the `get-session-token` api call

If the api call fails and your plugin isn't handling the failure, raise `awsumepy.UserAuthenticationError`.

---

## get_user_session_callback

This function is called after the `get_user_session` function is called.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
  - `user_session` : the result of the final `get_user_session` function call
- This function doesn't return anything.

---

## get_role_session

This function makes the `assume-role` api call to get the role credentials. It will only be called if the target profile is a role profile.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - profiles - the collected aws profiles
  - `user_session` : the result of the final `get_user_session` function call
  - `role_session` : the role session credentials from the previously called `get_role_session` function call
- Returns
  - the session credentials from the `assume-role` api call

If the api call fails and your plugin isn't handling the failure, raise `awsumepy.RoleAuthenticationError`.

---

## get_role_session_callback

This function is called after the `get_role_session` function is called.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
  - `user_session` : the result of the final `get_user_session` function call
  - `role_session` : the result of the final `get_role_session` function call
- This function doesn't return anything.

---

## post_awsume

- This function is called after the target profile's credentials have been received. It is called after the app's data to be exported has been set.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
  - `user_session` : the result of the final `get_user_session` function call
  - `role_session` : the result of the final `get_role_session` function call
- This function doesn't return anything.

---

## catch_profile_not_found

This function is called in the case that the target profile isn't found.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
- This function doesn't return anything.

---

## catch_invalid_profile

This function is called in the case that the target profile is invalid. A profile is valid if it is either a user profile with both `aws_access_key_id` and `aws_secret_access_key` or a valid role profile with both a `role_arn` and a `source_profile`.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
  - `profile` : the target profile
- This function doesn't return anything.

---

## catch_user_authentication_error

This function is called in the case that the `get-session-token` api call fails. This could be due to MFA Authentication failure, invalid credentials, etc.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
- This function doesn't return anything.

---

## catch_role_authentication_error

This function is called in the case that the `assume-role` api call fails.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
  - `profiles` : the collected aws profiles
  - `user_session` : the result of the final `get_user_session` function call
- This function doesn't return anything.

---

## get_profile_names

This function should return a list of profile names for each "awsume-able" profile your plugin will add. This function is primarily used for adding profile names to AWSume's auto-complete.

- Parameters
  - `app` : the AWSume app (See our documentation on the [app](https://github.com/trek10inc/awsume/wiki/Plugins-App))
  - `args` : the commandline arguments
- Returns
  - a list of profile names

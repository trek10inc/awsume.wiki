# AWSume Usage

## How AWSume works

AWSume works by setting environment variables to your AWS credentials. These are the environment variables that AWSume can modify:

``` bash
AWSUME_PROFILE
AWS_PROFILE
AWS_DEFAULT_PROFILE
AWS_ACCESS_KEY_ID
AWS_SECRET_ACCESS_KEY
AWS_SECURITY_TOKEN
AWS_SESSION_TOKEN
AWS_REGION
AWS_DEFAULT_REGION
```

- `AWSUME_PROFILE`
  - Contains the name of the profile currently AWSume'd
  - Always set upon successful AWSume of a profile
- `AWS_PROFILE`, `AWS_DEFAULT_PROFILE`
  - Points to the AWSume-created profile in the `~/.aws/credentials` file, Used for the auto-refresher
  - Set when running the auto-refresher
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`
  - Not set when run with the auto-refresher, otherwise will always be set
- `AWS_SECURITY_TOKEN`, `AWS_SESSION_TOKEN`
  - Temporary AWS credentials
  - Set whenever MFA is required or the profile is a role
- `AWS_REGION`, `AWS_DEFAULT_REGION`
  - Set to the region specified in the target profile. If no region is specified, it will refer to the `default` profile's region. If no region is specified in that profile, it will not be set

## Configuring AWSume

AWSume stores global settings here: `~/.aws/awsume.json`. You can modify these settings through the AWSume cli, like this:

``` bash
awsume --config option_name option_value
```

So, if you wanted to disable colored output, you would run:

``` bash
awsume --config colors false
```

You can get some help on what settings are configurable like this:

``` bash
$ awsume --config-help
OPTION  DESCRIPTION            VALUES         CURRENT
colors  enable colored output  True or False  True
...
```

## Using AWSume

This is something that changes from version to version.

You can check the version with `-v`.

``` bash
$ awsume -v
1.0.0
```

On a normal AWSume command, you first pass in the name of the profile you want to awsume.

``` bash
awsume <profile_name>
```

You can modify how AWSume collects the credentials for that profile. You can force-refresh the credentials (don't use any cache'd credentials) with `-r`.

``` bash
awsume <profile_name> -r
```

The `-u` flag will unset any AWS or AWSUME environemnt variable.

``` bash
awsume -u
```

The `-s` flag will display the commands that set the profile's credentials for the shell you're in.

``` bash
$ awsume <profile_name> -s
export AWSUME_PROFILE=<profile_name>
export AWS_SESSION_TOKEN=<session_token>
...
```

Combining the `-s` and `-u` flag will show the commands required to unset those variables.

``` bash
$ awsume -u -s
unset AWS_PROFILE
unset AWS_DEFAULT_PROFILE
unset AWS_SECRET_ACCESS_KEY
unset AWS_SESSION_TOKEN
unset AWS_SECURITY_TOKEN
unset AWS_ACCESS_KEY_ID
unset AWS_REGION
unset AWS_DEFAULT_REGION
unset AWSUME_PROFILE
```

List useful profile information with:

``` bash
$ awsume -l
========================AWS Profiles========================
PROFILE      TYPE  SOURCE      MFA?  REGION     ACCOUNT
default      User  None        No    None       Unavailable
client-dev   User  None        Yes   us-east-1  123456789012
client-prod  Role  client-dev  Yes   us-east-1  098765432109
```

Set a custom `RoleSessionName` when making the `assume-role` api call with the `--session-name` flag.

``` bash
awsume --session-name auditing
```

Make the `assume-role` api call with a custom duration-seconds

- There are three ways to do this. Some methods have a higher priority than others, meaning that their input will be used over others when provided.
  - Using the `--role-duration` flag
    ```bash
    awsume client-dev --role-duration 43200
    ```
    - This will call assume-role with the given value as the `duration-seconds` in the api call
    - Must be between 0 and 43200 (setting it to 0 will always call assume-role without the duration-seconds)
  - Setting a custom aws profile attribute
    - medium priority
    - Setting an individual profile's `role_duration` option will always use the extended duration when `awsume`ing that profile
      ``` ini
      [profile client-dev]
      role_arn = EXAMPLE
      source_profile = my-profile
      role_duration = 43200
      ```
    - NOTE: *This is not a canonical AWS option*
    - Setting to 0 will disable it
  - Setting the global `role-duration` AWSume option
    - lowest priority
      ```bash
      awsume --config role-duration 43200
      ```
    - Setting this option will cause AWSume to always use the extended duration (unless the given profile option or cli flag is 0)
    - Setting this option to 0 will disable it
  - NOTE: *if the given role duration is more than the role's configured "Maximum CLI/API Session Duration", an error will be thrown and an attempt at calling `awsume` without a custom role duration will automatically be made*
  - Custom duration role credentials will be cached and used on subsequent `awsume` calls (using a custom role duration) so long as they are valid and not yet expired

Start autoAwsume, an aws profile auto-refresher, for the given profile:

``` bash
awsume <profile_name> -a
```

Stop autoAwsume from refreshing that profile:

``` bash
awsume <profile_name> -k
```

Stop auto-refreshing all profiles:

``` bash
awsume -k
```

Install plugins with:

``` bash
awsume --install-plugin <url1> <url2>
```

Delete plugins with:

``` bash
awsume --delete-plugin <plugin_name>
```

Get info on the installed plugins with:

``` bash
$ awsume --plugin-info

Name: awsumeConsolePlugin
Author: Trek10, Inc.
Version: 1.0
Website: https://www.trek10.com/
Description: Open the AWS console in a browser after assuming the role

Name: myplugin
Author: Bob Smith
Version: 2.3
Website: https://bobsmith.com/
Description: Make AWSume a little more Bob Smith-y
```

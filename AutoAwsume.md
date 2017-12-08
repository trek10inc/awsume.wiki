## What is AutoAwsume?

AutoAwsume is Awsume's built-in role credential auto-refresher.

## Why do I care about it?

Well, AWS role credentials are only valid for a maximum of one hour. Once that hour is up, you're going to need to refresh those credentials, either by calling `aws sts assume-role` or using Awsume.

If you're working on a project, and need to be Awsume'd into a role for an extended amount of time (longer than an hour), you'll have to stop what you're doing once that hour is up, and re-Awsume your role credentials. This interrupts your flow of work. Our solution is AutoAwsume.

## How does it work?

When instructed to do so with the `-a` flag, Awsume will spin up a background process, AutoAwsume, that waits for your role credentials to expire. When they're about to expire, AutoAwsume automatically calls `assume-role` to refresh your role credentials.

Lets say you want to work under your `client-admin` role, whose source profile is `client-source`. If you want to Awsume `client-admin` credentials, but want them to be auto-refreshed when they expire, simply call `awsume client-admin -a`.

Then, Awsume will add an `auto-refresh-client-admin` profile to your `.aws/credentials` file, and export that profile to your environment's `AWS_PROFILE` and `AWS_DEFAULT_PROFILE` variables. Then, any AWS calls you make will be under that profile.

Now, while that is happening, AWSume spawned a background process, `autoAwsume`, that scanns through all profiles listed in your `~/.aws/credentials` file, and finds any that are prefixed with `auto-refresh-`. (In this case, it'd find a profile named `auto-refresh-client-admin`) AutoAwsume finds the credentials that will expire the soonest (whether that be the role's source profile credentials or the role credentials themselves) and waits for that moment before it runs again to refresh it.

## What about when I'm done working and I want to stop AutoAwsume?

Great question, I'm glad you asked! Awsume has the functionality built in to clean up and shut down AutoAwsume, so don't try to kill the process yourself, or else AutoAwsume's mess won't be cleaned up automatically.

To kill AutoAwsume is easy, just run `awsume -k [profile_name]`. This will stop AutoAwsume from refreshing the profile given by `[profile_name]`. If there are no more profiles left for AutoAwsume to keep an eye on, Awsume will clean up AutoAwsume's mess and shut it down.

If you want to kill AutoAwsume and stop all profiles from being auto-refreshed, just run `awsume -k`.

## Notes and Warnings

There are a few things to keep in mind when working with AutoAwsume:

- AutoAwsume stores auto-refreshed profile information in your `~/.aws/credentials` file. AutoAwsume only adds and removes auto-refreshed profiles, and doesn't touch the other profiles in your `~/.aws/credentials` file.
- When running autoAwsume on Windows using Command Prompt, the window that runs AutoAwsume will be visible, but minimized, whereas if you were to run it on OS X, Linux, or Windows using PowerShell, AutoAwsume would not be given its own window.
- When working on Windows, use the same shell to shut autoAwsume down that you used to start it up. Do not try to close the autoAwsume process with PowerShell if it has been started with Command Prompt, and vise versa.
- AutoAwsume works using the `AWS_PROFILE` and `AWS_DEFAULT_PROFILE` environment variables that point to a specific profile in your `.aws/credentials` file, so when that profiles' source profile credentials expire (They usually last around 12 hours), you may get an error telling you that `The config profile ([profile]) could not be found`. If this happens just call AWSume again to continue working.
- Only use the `awsume [profile] -k` option to stop the background process, do not run a `kill` command or terminate the process yourself without AWSume.

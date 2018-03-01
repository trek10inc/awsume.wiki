## Lets make a plugin!

We'll start by creating our `.yapsy-plugin` file that will contain information about our plugin.

``` ini
[Core]
Name = super_cool
Module = super_cool.py

[Documentation]
Author = Trek10, Inc.
Version = 1.0.0
Website = http://trek10.com/
Description = Adds functionality
```

Now that we have that made, lets then create the boilerplate for our plugin:

``` python
from yapsy import IPlugin # import the plugin class
from awsume import awsumepy # just in case we need anything in the awsumepy library

class SuperCool(IPlugin): # The class that will contain the plugin's functions
    TARGET_VERSION = 'x.y.z' # The version of awsume this plugin targets
```

Now we technically have a plugin, however this plugin isn't adding any additional functionality, so lets do that!

---

Alright, now lets start by adding arguments to AWSume. Add a method to our `SuperCool` plugin class called `add_arguments`.

``` python
class SuperCool(IPlugin):
    # ...
    def add_arguments(argument_parser):
        argument_parser.add_argument('--say-hello',
                                     action='store_true',
                                     default=False,
                                     dest='greet',
                                     help='Say hello!')
        argument_parser.add_argument('--my-get-session-token',
                                     action='store_true',
                                     default=False,
                                     dest='myGetSessionToken',
                                     help='Use a custom get-session-token call')
        return argument_parser
```

So now if the plugin is installed and you run `awsume -h`, you'll see both of those arguments added to the usage dialogue.

---

Now lets add some *real* functionality. Lets start by implementing our greeting. We just want AWSume to greet us when this flag is passed, and not interfere with the rest of AWSume, so lets implement the greeting in the `pre_awsume` function.

``` python
class SuperCool(IPlugin):
    # ...
    def pre_awsume(app, args):
        if args.greet:
            awsumepy.safe_print('Hello, user! Thanks for using my plugin!')
```

Note that we're using `awsumepy.safe_print` to display a message to the user. This is because `awsumepy` exports data to the shell wrappers through `stdout`, and a good way to ensure that we don't interfere with `stdout` is to print to `stderr`, which is exactly what the `awsumepy.safe_print` function does.

---

Lets impliment the custom `get-session-token` api call.

``` python
class SuperCool(IPlugin):
    # ...
    def get_user_session(app, args, profiles, cache_path, user_session):
        if args.myGetSessionToken:
            try:
                session = custom_get_session()
                return session['Credentials']
            except Exception e:
                raise awsumepy.UserAuthenticationError
        else:
            return user_session # return the previous user_session
```

Note that it's important to return the previous `user_session` for any case in which your function doesn't return its own session credentials. The same concept applies to the `get_role_session` function.

---

Now we have a plugin developed! You can distribute that plugin and other people can make use of your extended functionality.
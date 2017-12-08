## Awsume plugins, whaaaat?

AWSume is now extensible; you can write your own plugins to extend the functionality of AWSume to your needs.

There are various types of plugins you can write, and there is some boilerplate that you must use when writing them.

## How do I make plugins for Awsume?

Your plugins must be written in Python. AWSume uses *Yapsy* as it's plugin manager.

The plugins must be placed in the `~/.aws/awsumePlugins/` directory. You must create two files for each plugin you make:

- `plugin_name.py`
- `plugin_name.yapsy-plugin`

The contents of the `.yapsy-plugin` file should be:

``` ini
[Core]
Name = plugin_name
Module = plugin_name.py

[Documentation]
Author = John Doe
Version = 0.0.0
Website = http://super-awsume-plugin.com/
Description = This plugin does something awsume.
```

The `plugin_name.py` file should contain:

``` python
from yapsy import IPlugin
from awsume import awsumepy

class SomePlugin(IPlugin):
    TARGET_VERSION = 'x.y.z'
    def function_name(self):
        #Do new things
        return someImportantData
```

## Is there anything I need to know before I get started?

It's good to keep these things in mind:

- The `awsumepy` library has a lot of functions that could help in writing plugins.
- Each plugin class should have a `TARGET_VERSION` so that Awsume can alert the user if Awsume has had a major version update, since the plugin may not function the same.
- If you want to print something to the user, never print to `stdout`, it's a good idea to print to `sys.stderr`. This is because the Awsume shell wrapper is capturing all output to `stdout` from Awsumepy, and if you interfere with that, it may break Awsume.
  - If you intend to send data to the shell wrapper, ***knowing how Awsume and the shell wrappers work***, do so through the `out_data` object that is passed into most plugin functions. The definition of that object is as follows:

``` python
class OutData():
    """
    Contains the data to be sent to the shell wrappers;
    Will only store the first data added to it
    """
    data = ''
    def set_data(self, added_data):
        if not self.data:
            self.data = added_data
    def print_data(self):
        print(self.data)
```

As you can see, the only data that will be sent to the shell wrappers is the very first data sent to the object. Don't call `print_data`, Awsumepy will call that on its own. Again, **it is important to understand the shell wrappers and how they parse data before manipulating this aspect of the Awsume workflow.** The shell wrappers are not extensible, only the part of Awsume that runs in Python.

- [Add Arguments](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Add-Arguments)
- [Handle Arguments](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Handle-Arguments)
- [Get Config Profile List](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Get-Config-Profile-List)
- [Get Credentials Profile List](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Get-Credentials-Profile-List)
- [Get Config Profile](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Get-Config-Profile)
- [Get Credentials Profile](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Get-Credentials-Profile)
- [Handle Profiles](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Handle-Profiles)
- [Get User Credentials](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Get-User-Credentials)
- [Handle Gettting Role Credentials](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Handle-Gettting-Role-Credentials)
- [List Roles and Users](https://github.com/trek10inc/awsume/wiki/Plugin-Function---List-Roles-and-Users)
- [Post Awsume](https://github.com/trek10inc/awsume/wiki/Plugin-Function---Post-Awsume)

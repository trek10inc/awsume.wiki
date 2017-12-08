# Handle Arguments

- ***Function Name:*** `handle_arguments_func`
- ***Arguments:***
  - `arguments` What was returned from `add_arguments_func`
  - `app` The App object itself that contains all of the AWSume functions
  - `out_data` The OutData class object that holds the data to be sent to the shell wrappers

This function is called to handle anything special that should happen when an argument is in a certain state. For instance, when the `-v` flag is given we want to display the version. The displaying of the version is handled in the default `handle_arguments_func`. For any arguments you add, this is where you can handle those arguments. It is called after all arguments have been added. This function does not return anything.

``` python
from __future__ import print_function
import sys, argparse
from yapsy import IPlugin
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def handle_arguments_func(self, arguments, out_data):
        awsumepy.handle_command_line_arguments(arguments, app)
        if arguments.special_flag:
            print("Special flag triggered! Aborting!", file=sys.stderr)
```

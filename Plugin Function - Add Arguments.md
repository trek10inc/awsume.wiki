# Add Arguments

- ***Function Name:*** `add_arguments_func`
- ***Arguments:***
  - `argParser` An `ArgumentParser` object from Python's *ArgParse* library

This function simply adds arguments to AWSume's argument parser. To add an argument is very simple, you just have to invoke Python's *ArgParse* `add_argument` function on the `argParser`. This function requires you to return that object for your changes to take place. This plugin will always be called along with the default `add_arguments` function.

``` python
import argparse
from yapsy import IPlugin
from awsume import awsumepy

class SomePlugin(IPlugin.IPlugin):
    def add_arguments_func(self, awsumeArgParser):
        #new special flag
        awsumeArgParser.add_argument('-x', action='store_true', default=False,
                dest='special_flag',
                help='Trigger a special event')
        return awsumeArgParser
```

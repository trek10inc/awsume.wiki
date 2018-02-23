## AWSume's App object

AWSume passes an `app` object to many of the implementable plugin functions. This app object may be useful, but it's very important to understand how it works.

The app's purpose is to:

- store any plugin functions
- execute AWSume's workflow
- export data to the shell wrappers.

The plugins are automatically stored, but you can get a list of valid function types with `app.validFunctions`. AWSume's workflow is located in the app's `run` method. It's not advised to work with this method.

Something that a plugin may find useful is the app's `set_export_data` method, which would be used like this:

``` python
data_list = [
    str('AWSUME_1 in the shell wrapper'),
    str('AWSUME_2 in the shell wrapper'),
    str('AWSUME_3 in the shell wrapper'),
    str('AWSUME_4 in the shell wrapper'),
    str('AWSUME_5 in the shell wrapper'),
]
export_data = {
    'AWSUME_FLAG' : 'AWSUME_FLAG in the shell wrapper',
    'AWSUME_LIST' : data_list
}
app.set_export_data(export_data)
```

Again, **It is very important that you understand how the shell wrappers work before you use this method**. The `set_export_data` method will only store the first data that is given to it, so it could be very easy to break the functionality of AWSume. You can find the shell wrappers [here](https://github.com/trek10inc/awsume/tree/master/awsume/shellScripts).

The app also has other methods that a plugin shouldn't work with:

- `register_function` which handles registering plugin functions into the app
- `export_data` which actually exports the data to the shell wrappers. Calling this at an inappropriate time could break the functionality of AWSume.
# Awsume plugins, what?

AWSume is now extensible; you can write your own plugins to extend the functionality of AWSume to your needs. Your plugins must be written in Python. AWSume uses *Yapsy* as it's plugin manager. The plugins must be placed in the `~/.aws/awsumePlugins/` directory. You must create two files for each plugin you make:

- `plugin_name.py`
- `plugin_name.yapsy-plugin`

The `plugin_name.yapsy-plugin` file contains information about the plugin itself.

The `plugin_name.py` file contains the extended functionality.

---

## Installing Plugins

AWSume makes it easy to install plugins. You can install a plugin with one simple command:

``` bash
awsume --install-plugin <url1> <url2>
```

Where `url1` and `url2` are urls to the `.py` and `.yapsy-plugin` plugin files. AWSume will cache the urls so that you won't need to remember them each time, for instance the first time you install any given plugin, it'll look like this:

``` bash
awsume --install-plugin https://url.com/myplugin.py https://url.com/myplugin.yapsy-plugin
```

Now when you need to reinstall that plugin, if it was updated for instance, all you need to do is execute:

``` bash
awsume --install-plugin myplugin.py myplugin.yapsy-plugin
```

---

## Is there anything I need to know before I get started?

It's good to keep these things in mind:

- The `awsumepy` library has a lot of functions that could help in writing plugins.
- Each plugin class should have a `TARGET_VERSION` so that Awsume can alert the user if Awsume has had a major version update, since the plugin may not function the same.
- Most plugin functions are called *alongside* the default functions.
- If you want to print something to the user, never print to `sys.stdout`, it's a good idea to print to `sys.stderr`. This is because the Awsume shell wrapper is capturing all output to `stdout` from Awsumepy, and if you interfere with that, it may break Awsume.
  - If you intend to send data to the shell wrapper, ***knowing how Awsume and the shell wrappers work***, do so through the `export_data` method of the awsume app object that is passed into most plugin functions. The function acc

The only data that will be sent to the shell wrappers is the very first data sent to the object. Awsumepy will handle exporting that data to the shell wrappers. Again, **it is important to understand the functionality of the shell wrappers and how they parse data before manipulating this aspect of the Awsume workflow.** The shell wrappers are not extensible, only the part of Awsume that runs in Python.

It's a good idea to understand the AWSume workflow when writing plugins. There are various steps AWSume takes in order to function properly:

1. First AWSume parses the arguments into an `ArgParse` object.
2. Then, AWSume runs the `pre_awsume`, which is where any operations, that need to be executed before the main AWSume workflow, are stored.
3. AWSume them collects the aws profiles and combines all source profile's credentials into any existing role profiles.
4. Then the `get-session-token` api will be called, getting the user/source profile's session credentials.
5. Then, if the targeted profile is a role, the `assume-role` api will be called, getting the role profile's session credentials.
6. Then the data will be exported to AWSume's shell wrappers and the correct environment variables will be set to the session's credentials.

---

## How does it work?

You extend AWSume's functionalty through defining class methods to a plugin object. There are a variety of compatible function prototypes. Review our [plugin function prototype](https://github.com/trek10inc/awsume/wiki/Plugins-Types) guide. Any of the plugin function prototypes that you define will be added to AWSume. Other functions won't influence the AWSume workflow.

To get started writing your own plugins, check out our [Getting started with plugins](https://github.com/trek10inc/awsume/wiki/Plugins-Getting-Started) page!

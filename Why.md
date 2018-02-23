# Alright, I get what it does, but what *is* AWSume?

So AWSume is a two-part package. When you install AWSume with pip, you get two executables. You get *Awsumepy*, which is the part of AWSume that runs in Python, and you also get AWSume, which is the shell wrapper around Awsumepy.

# Why does it need a shell wrapper?

AWSume works by setting environment variables to your AWS role/user credentials.

Lets say you have a python script to set environment variables, but when you run that script, you notice your environment variables aren't set? What gives?!

The answer Python setting the environment variables only modifies the environment of Python's subprocess, not your terminal's environment. A solution to this issue is to put the environment-modifying parts of the process into a shell script, so that you're able to source the shell script (`source myScript.sh` or `. myScript.sh`). This is why AWSume puts an alias definition for itself within your `bashrc` file.

# Okay, but why does it have to be in Python? Why not make the whole thing in a shell script?

Once upon a time, we did that. However, we had multiple code bases, for different common shells (Bash, PowerShell, Zsh, etc).

This became cumbersome when we wanted to add a feature. So to help that, we moved the environment-modifying parts of AWSume into tiny shell wrappers, and moved the bulk of AWSume's functionality into a python script.

This allows AWSume to be more cross-platform, and easier to install. Now, you only need to run `pip install awsume`.

Not only that, we have a convenient [plugin system](https://github.com/trek10inc/awsume/wiki/Plugins) available for anyone to make use of!

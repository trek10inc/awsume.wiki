# Alright, I get what it does, but what *is* Awsume?

So Awsume is a two-part package. When you install Awsume with pip, you get two types of executables. You get *Awsumepy*, which is the part of Awsume that runs in Python, and you also get Awsume, which is the shell wrapper around Awsumepy.

# Why do I need a shell wrapper?

Awsume works by setting environment variables to your AWS role/user credentials.

Lets say you have a python script to set environment variables, but when you run that script, you notice your environment variables aren't set? What gives?!

The answer Python setting the environment variables only modifies the environment of Python's subprocess, not your terminal's environment. A solution to this issue is to put the environment-modifying parts of the process into a shell script, so that you're able to source the shell script.

# Okay, but why does it have to be in Python? Why not make the whole thing in a shell script?

Once upon a time, we did that. However, we had multiple code bases, for different common shells (Bash, PowerShell, Zsh, etc).

This became cumbersome when we wanted to add a feature. So to help that, we moved the environment-modifying parts of Awsume into tiny shell wrappers, and moved the bulk of Awsume into a python script.

This allows Awsume to be more cross-platform, and easier to install. Now, you only need to run `pip install awsume`.

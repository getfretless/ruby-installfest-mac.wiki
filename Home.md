# Ramping up to Rails: INSTALLFEST

# Terminal

You'll be using Terminal throughout the setup process. You can find it at `/Applications/Utilities/Terminal.app` or by searching for Terminal in Spotlight.

![Terminal.app](http://davestrus.com/images/terminal.png)

You'll be using Terminal frequently enough that we recommend keeping it in your Dock.

When you launch Terminal, it will run a UNIX shell called Bash. Bash will present a command prompt, indicated by `$`. In this guide, we'll include the `$` symbol when indicating commands that you should run in Bash. You should not type the `$` symbols themselves into Bash.

# Xcode Command Line Tools

Type the following command in the Terminal:

```shell
$ gcc --version
```

If you see something roughly like this...

```shell
Configured with: --prefix=/Applications/Xcode.app/Contents/Developer/usr --with-gxx-include-dir=/usr/include/c++/4.2.1
Apple LLVM version 6.1.0 (clang-602.0.49) (based on LLVM 3.6.0svn)
Target: x86_64-apple-darwin14.3.0
Thread model: posix
```

... then you already have the Command Line Tools and may skip to the next section. Otherwise, read on.

The `gcc` command should popup an alert to install the developer tools. Just click the **Install** button. You can ignore the "Get Xcode" button.

Once it's finished installing, try the `gcc` command again, looking for the output described earlier.

```shell
$ gcc --version
Configured with: --prefix=/Applications/Xcode.app/Contents/Developer/usr --with-gxx-include-dir=/usr/include/c++/4.2.1
Apple LLVM version 6.1.0 (clang-602.0.49) (based on LLVM 3.6.0svn)
Target: x86_64-apple-darwin14.3.0
Thread model: posix
```

### [[Next: Homebrew and Git|01 Homebrew and Git]]

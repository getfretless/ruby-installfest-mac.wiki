# Homebrew

[Homebrew](http://brew.sh) is a package manager for OS X. That is, it manages the installation of certain software—especially UNIX tools—and the installed versions of that software.

Install Homebrew with the following command:

```shell
$ ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

# Git

Git is a source code management tool. The Xcode command-line tools should have already installed Git. Find out by entering the following command:

```shell
$ git --version
```

If you see `git version 2.3.6`, then you have Git and it is up-to-date.

If your Git version is up-to-date, skip to the Git Configuration section. If it's not installed, or if it's out of date, read on.

## Installing Git with Homebrew

If you do not have Git installed at all, or if your version is out of date, run the following command to install the latest version:

```shell
$ brew install git
```

Now check your Git version again.

```shell
$ git --version
```

You should see an up-to-date version number.

The next time a new version of Git is released, just type the following commands:

```shell
$ brew update           # This updates Homebrew so it knows about the latest versions.
$ brew upgrade git      # This upgrades Git itself.
```

# Configuring Git

Next, tell Git what name and email address it should use to sign code that you've authored. Enter the following commands, substituting your actual name and email address:

```shell
$ git config --global user.name "Your Full Name"
$ git config --global user.email "youremailaddress@example.com"
```

### [[Next: Ruby and Ruby on Rails|02 Ruby and Ruby on Rails]]

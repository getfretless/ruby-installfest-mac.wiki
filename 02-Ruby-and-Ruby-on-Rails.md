# RVM

RVM manages the versions of Ruby installed on your machine, since as a developer you may have different projects that use different versions.

Install RVM with the command below:

```shell
$ curl -L get.rvm.io | bash -s stable
```

To confirm that it's working:
```shell
$ rvm -v
rvm 1.26.0 (latest) by Wayne E. Seguin <wayneeseguin@gmail.com>, Michal Papis <mpapis@gmail.com> [https://rvm.io/]
```

To configure RVM to use Homebrew on an ongoing basis:
```shell
$ rvm autolibs homebrew
```

# Ruby

Install the latest stable version of Ruby.

```shell
$ rvm install 2.2.2
```

If `rvm install 2.2.2` says `autoreconf was not found in the PATH`...

```shell
$ brew install automake
```

...and try again.

Now that it's installed, we'll tell RVM to use this version of Ruby by default:
```shell
$ rvm --default use 2.2.2
```

# Rubygems

Rubygems is a package manager for Ruby. It is installed along with Ruby itself.

Type the following command:

```shell
$ echo 'gem: --no-ri --no-rdoc' >> ~/.gemrc
```

This tells the `gem` command that we never want to build offline gem documentation when installing gems.

Mostly this will save you a lot of time while bundling.

## Install and Update Gems

To make things easier, we'll install some essentials in our global gemset. First, let's be sure we're using the global gemset, and then update any pre-installed gems to their latest versions.

```
$ rvm gemset use global
$ gem update
```

Now install Bundler, which used to be a default gem, but isn't anymore.

```
$ gem install bundler
```

# Ruby on Rails

There's one more gem we'll need to install.

```
$ gem install rails
```

Confirm that it's installed:
```shell
$ rails -v
```

### [[Next: PostgreSQL|03 PostgreSQL]]

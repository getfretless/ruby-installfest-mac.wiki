# PostgreSQL

## Install PostgreSQL server

PostgreSQL is a powerful Open Source database management system. Install it with Homebrew.

```shell
$ brew install postgresql
```

## Start PostgreSQL server

You can start your database server using either of the following commands:

```shell
$ postgres -D /usr/local/var/postgres
```

OR

```shell
$ pg_ctl -D /usr/local/var/postgres -l /usr/local/var/postgres/server.log start
```

### [[Next: Atom|04 Atom]]

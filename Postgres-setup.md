## 1. Install Postgres

### Linux

Install via your package manager (e.g. `apt-get install postgres`). Many distros come with postgres already installed.

### Mac

Install the [Postgres app](https://postgresapp.com/) (recommended) or install the via a package managaer like [Homebrew](https://brew.sh/).

If you installed the Postgres app, start it up, then select "Postgres 9.6" and click "Run".

### Windows

Install the [Windows version of Postgres](https://www.postgresql.org/download/windows/).

## 2. Create an `eve_roster` database

### Linux

Either this:

```
$ createdb eve_roster
```

or this:

```
psql -c "CREATE DATABASE eve_roster;"
```

### Mac

If using the Postgres app, it's recommended that you add
`/Applications/Postgres.app/Contents/Versions/latest/bin` to your `$PATH`.

If you did, or if you installed via Homebrew, then see the Linux instructions
above. If you didn't, open the Postgres app and double-click on any of the
existing databases (e.g. "template1" or "postgres" or "`<your_username>`"). This
should open a psql session with that database. From there, see the Windows
instructions, below.

### Windows

Open the psql interface and run the following (don't forget the semicolon!):

```
CREATE DATABASE eve_roster;
```
## Install dependencies and toolchain

1. Install [node]
2. Install [nf]
3. `npm install` stuff

## Install postgres

### Linux

Install via your package manager (e.g. `apt-get install postgres`). Many distros come with postgres already installed.

### Mac

Install the [Postgres app] (recommended) or install the via a package managaer like [Homebrew].

If you installed the Postgres app, start it up, then select "Postgres 9.6" and click "Run".

### Windows

Install the [Windows version of Postgres].

## Create an `eve_roster` database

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

If you did, or if you installed via Homebrew, then see the Linux instructions,
above. If you didn't, open the Postgres app and double-click on any of the
existing databases (e.g. "template1" or "postgres" or "`<your_username>`"). This
should open a psql session with that database. From there, see the Windows
instructions, below.

### Windows

Open the psql interface and run the following (don't forget the semicolon!):

```
CREATE DATABASE eve_roster;
```

## Set up your environment variables

1. Make a copy of `env.sample` and rename it to `.env`
2. Set `SSO_CLIENT_ID=c8567d939b65494d9a9f0caa97789c39`
3. Set `SSO_SECRET_KEY=JaEeWZxu7T75tCWs3TdIpIe7GfkdO7DRUB6wfS49`
4. Modify `DATABASE_URL` to be of the form
   `postgres://<username>@localhost:<port>/eve_roster`. `<port>` is probably
   5432. `<username>` is probably your local username on the system.


## Initialize the server


```
$ nf run node bin/updatedb.js
````





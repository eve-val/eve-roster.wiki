Follow these instructions if you want to start developing the roster.

## 1. Install dependencies and toolchain

1. Install the "current" version of [Node.js](https://nodejs.org/en/) and [Yarn classic](https://classic.yarnpkg.com/en/docs/install).
2. Install [node-foreman](https://github.com/strongloop/node-foreman):  
`yarn global add foreman`
3. Install NPM packages:  
`$ cd <project root>`  
`$ yarn install`

### Windows-specific

If you are on windows, make sure to install the windows build tools for yarn either as prompted by the installer or with `yarn global add windows-build-tools` from an administrator shell terminal.

## 2. Install Postgres

Follow the [[Postgres installation instructions|postgres-setup]].

## 3. Set up your environment variables

1. Make a copy of `env.sample` and rename it to `.env`
2. Set `SSO_CLIENT_ID=c8567d939b65494d9a9f0caa97789c39`
3. Set `SSO_SECRET_KEY=JaEeWZxu7T75tCWs3TdIpIe7GfkdO7DRUB6wfS49`
4. Make sure `PORT=8081` is set, as this port is part of the callback url in the ESI Application description

### Non-Linux
4. Modify `DATABASE_URL` to be of the form
   `postgres://<username>@localhost:<port>/eve_roster`. `<port>` is probably
   5432. `<username>` is probably your local username on the system.
### Linux
4. Commend out the `DATABASE_URL` line.
5. Add `DATABASE_HOST=localhost`
6. Add `DATABASE_USER=postgres`
7. Add `DATABASE_NAME=eve_roster`
8. Add `DATABASE_PASS="secret"` (where the password is what you configured when setting up Postgres).
9. Uncomment the `DB_FILE_NAME` line.

## 4. Compile & initialize the server

1. In a _separate terminal_, compile the server:  
`$ yarn run watch-server`
2. Back in your original terminal, initialize the database tables:  
`$ nf run yarn run updatedb`
3. Start the server:  
`$ nf start`

## 5. Configure the server

1. Load up the site at [[http://localhost:8081]]
2. Log in with one of your EVE characters. This account will be marked as an administrator.
3. Navigate to `Admin > Setup`. Paste the following:  
```
{
  "siggy": {
    "username": "your_username",
    "password": "your_password"
  },
  "corporations": [
    {
      "id": 98477920,
      "membership": "full",
      "titles": {
        "Demi-dog": "admin",
        "Junior SOUND FC": "provisional_member",
        "Official SOUND FC": "full_member",
        "Staff": "admin"
      }
    },
    {
      "id": 98240827,
      "membership": "affiliated",
      "titles": {}
    },
    {
      "id": 98465171,
      "membership": "affiliated",
      "titles": {}
    },
    {
      "id": 98237970,
      "membership": "affiliated",
      "titles": {}
    }
  ]
}
```
4. Note that unless you own a character that is a Director of a corporation, roster sync will fail for that corporation. This may not matter, depending on what you're working on. If you need to test roster sync, hit up staff to make you a Director of Never Bend the Deadline (98237970).
6. If you want to work on the SRP system, enable "Track SRP" and select a sane date to start from (past couple months should be fine).
7. Navigate to `Admin > Tasks`. Run `Update SDE`.
8. If you have Director privs on any corporation, consider running `Sync roster` and `Sync combat activity`. If you're working with SRP, run `Sync corp killmails`. These tasks will run automatically eventually, but many of them are on a 24-hour schedule.

## 6. Write code!

It's strongly recommended that you [[configure and use VS Code|vscode-setup]] when developing.

More helpful information in the [[workflow tips|development-workflow]].
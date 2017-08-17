Follow these instructions if you want to start developing the roster.

## 1. Install dependencies and toolchain

1. Install the "current" version of [Node.js](https://nodejs.org/en/).
2. Install [node-foreman](https://github.com/strongloop/node-foreman):  
`npm install -g foreman`
3. Install NPM packages:  
`$ cd <project root>`  
`$ npm install`

## 2. Install Postgres

Follow the [[Postgres installation instructions|postgres-setup]].

## 3. Set up your environment variables

1. Make a copy of `env.sample` and rename it to `.env`
2. Set `SSO_CLIENT_ID=c8567d939b65494d9a9f0caa97789c39`
3. Set `SSO_SECRET_KEY=JaEeWZxu7T75tCWs3TdIpIe7GfkdO7DRUB6wfS49`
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
`$ npm run watch-server`
2. Back in your original terminal, initialize the database tables:  
`$ nf run npm run updatedb`
3. Start the server:  
`$ nf start`

## 5. Configure the server

1. Load up the site at [[http://localhost:8081]]
2. Log in with one of your EVE characters. This account will be marked as an administrator.
3. Navigate to `Admin > Setup`. Ask someone in #roster to send you a copy of their setup. Paste it in and save.
4. Navigate to `Admin > Tasks`. Run the `syncRoster` task. Check to make sure it completes without error. If so, you're ready to go!

## 6. Write code!

More helpful information in the [[workflow tips|development-workflow]].
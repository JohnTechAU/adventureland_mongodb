# Adventure Land - The Code MMORPG (MongoDB Edition)

https://adventure.land

A full Node.js + MongoDB port of [Adventure Land](https://github.com/kaansoral/adventureland), originally built on Python 2 / Google App Engine / Datastore. This version replaces all of that with Express, Socket.IO, and MongoDB.

**Please consider supporting Adventure Land on Patreon: https://www.patreon.com/AdventureLand**

## Repositories

This project is split across three repositories:

| Repository | Description |
|---|---|
| [adventureland_mongodb](https://github.com/kaansoral/adventureland_mongodb) | Main game — Express backend, game server, client assets |
| [common_engine](https://github.com/kaansoral/common_engine) | Shared engine — Express init, MongoDB transactions, request handling, admin tools |
| [adventureland_secretsandconfig](https://github.com/kaansoral/adventureland_secretsandconfig) | Config template — keys, options, server definitions (all values randomized/empty) |

## Quick Start

### 1. Clone all three repositories

```sh
# Main game
git clone https://github.com/kaansoral/adventureland_mongodb.git adventureland

# Shared engine (symlinked as adventureland/common)
git clone https://github.com/kaansoral/common_engine.git common

# Config template (symlinked as adventureland/secretsandconfig)
git clone https://github.com/kaansoral/adventureland_secretsandconfig.git secretsandconfig
```

### 2. Create symlinks

```sh
cd adventureland
ln -s ../common common
ln -s ../secretsandconfig secretsandconfig
```

On Windows, use `mklink` from an **elevated** (Run as Administrator) Command Prompt instead:

```bat
cd adventureland
cmd /c mklink /D common ..\common
cmd /c mklink /D secretsandconfig ..\secretsandconfig
```

### 3. Install dependencies

```sh
# Main backend
npm install

# Game server
cd node
npm install
cd ..
```

### 4. Set up MongoDB

Install MongoDB locally or use a hosted instance.

**MongoDB must run as a replica set** — even a single local node. The game uses multi-document transactions, which MongoDB only allows on replica set members. A standalone `mongod` starts fine and the server connects, but account creation fails with:

```
Transaction numbers are only allowed on a replica set member or mongos
```

To run a single-node replica set locally, add this to your `mongod` config (e.g. `/etc/mongod.conf`, or `mongod.cfg` on Windows) and restart MongoDB:

```yaml
replication:
  replSetName: "rs0"
```

Then initiate the set once, using `mongosh` (the MongoDB Shell is a separate download — it no longer ships with the server):

```sh
mongosh
> rs.initiate()
```

Hosted MongoDB Atlas clusters are already replica sets, so no extra setup is needed there.

The MongoDB connection is configured in `secretsandconfig/keys.js` via a single connection-string URI plus a name and an options object — note the `replicaSet` parameter in the URI:

```js
mongodb_uri: "mongodb://127.0.0.1:27017/adventureland?replicaSet=rs0",
mongodb_name: "adventureland",
mongodb_config: {}, // driver options, e.g. { tlsCAFile: path.resolve(__dirname, "your-ca.crt") } for TLS
```

For authenticated/hosted instances, put the credentials in the URI (e.g.
`mongodb+srv://user:password@cluster.example.net/adventureland`) and any TLS/CA options in `mongodb_config`.

### 5. Configure keys

Open `secretsandconfig/keys.js`. The keys auto-generate random values on each startup, which is fine for local development. For production, set fixed values:

- **`ACCESS_MASTER`** — Admin access key (used for server eval/render, admin tools)
- **`SERVER_MASTER`** — Server-to-server authentication
- **`BOT_MASTER`** — Bot authentication key
- **Stripe keys** — Only needed if you want payments
- **Steam/Discord/Apple keys** — Only needed for those platform integrations
- **Amazon SES** — Only needed for sending emails (verification, password reset)

### 6. Add a hosts entry (optional)

```sh
# Add to /etc/hosts (or C:\Windows\System32\drivers\etc\hosts on Windows)
127.0.0.1       adventure.test
```

Then update `secretsandconfig/options.js`:
```js
base_url: "http://adventure.test",
```

Or just use `http://localhost:8090` — the default config works without any hosts entry. Include the port: `base_url` must point at the port the backend actually listens on, otherwise generated links and redirects (verification emails, OAuth callbacks, selection screen) break.

### 7. Start the backend

```sh
node main.js
```

The backend starts on port **8090** (configurable in `secretsandconfig/options.js`). Visit http://localhost:8090

### 8. Start the game server

```sh
cd node
node server.js local
```

The argument is a key from `servers` in `secretsandconfig/options.js`. The default `local` server runs on port **7192**.

> **Run both at once.** The backend (`node main.js`) and the game server (`node server.js local`) must run **simultaneously in separate terminals**. The backend proxies game traffic to the game server, so running only the backend leaves the client unable to connect — you'll see `fetch failed` / `ECONNREFUSED` errors until the game server is also up.

## Seeding Game Data

The database needs map data and game entities to function. You have two options:

### Option A: Import from the RDBMS dump (recommended)

The original AppEngine development database is available at:
https://github.com/kaansoral/adventureland-appserver/blob/main/storage/db.rdbms

This SQLite file contains users, characters, maps, and all game data from the development server.

Use the migration scripts in `agentic/` to import this data into MongoDB:

```sh
# Set up Python environment
cd agentic
python3 -m venv .venv
source .venv/bin/activate
pip install pymongo

# Run the RDBMS migration (reads db.rdbms, writes to MongoDB)
python _migrate_rdbms.py
```

See `agentic/` for additional fix scripts that handle ID prefixing, repeated fields, and other migration edge cases. The scripts are documented in `CLAUDE.md`.

### Option B: Start fresh

The game will create entities as needed. You can sign up for a new account through the web UI. You'll need to populate map data for the game server to function — the BFS precomputation (`node/precompute_bfs.js`) depends on map geometry being in the database.

## Project Structure

```
adventureland/
  main.js                  # Express backend (port 8090)
  api.js                   # API endpoints (REF pattern)
  adventure_functions.js   # Game functions (auth, characters, servers, etc.)
  models.js                # MongoDB model definitions
  crons.js                 # Scheduled tasks
  filters.js               # Nunjucks template filters
  node/
    server.js              # Game server (Socket.IO)
    server_functions.js    # Game logic
    precompute_bfs.js      # BFS pathfinding precomputation
    precomputed_map_data.js # Generated BFS data
  design/                  # Game data (items, monsters, maps, skills, etc.)
  htmls/                   # Nunjucks templates
  js/                      # Client-side JavaScript
  css/                     # Stylesheets
  images/                  # Game art and tilesets
  sounds/                  # Sound effects and music
  agentic/                 # Migration and data fix scripts
  common -> ../common      # Symlink to common_engine
  secretsandconfig -> ...  # Symlink to your config
```

## Making Yourself Admin

With `Local: true` and `unsecure_admin: true` in options.js, visit:

```
http://localhost:8090/admin/make/user/admin
```

While logged in. This sets `user.admin = true` on your account, giving access to `/admin/executor` and `/admin/renderer`.

With `Local: true` and `unsecure_admin: true`, all users are treated as admin automatically. This only works from localhost connections.

## Self-Hosting Configuration

Adventure Land is sold as a finished game, so its default behavior is gated for paying/verified players. If you're self-hosting your own server, three optional flags in `secretsandconfig/options.js` let you open it up. **Each flag defaults to the original (gated) behavior when unset** — you only change behavior by explicitly setting it to `false`. Any value other than `false` is treated as the default.

| Option | Default behavior (unset) | Set to `false` |
|---|---|---|
| `purchase_required` | Web signup is blocked in production; players must use an Electron/Steam/Mac client | Opens web signup so anyone can register from the browser |
| `enforce_purchase_debuff` | Players without a Steam/Mac copy get the `authfail` debuff (−85% luck/gold, −20% xp) and can't claim rewards | Drops the authfail penalty (and clears any existing one) and its reward gating |
| `enforce_verification_debuff` | Players with an unverified email get the `notverified` debuff (−25% luck/gold) and can't claim rewards | Drops the notverified penalty and its reward gating |

> **Note on email verification:** Verification emails are sent via AWS SES. If SES isn't configured, no player can ever verify their email, so the `notverified` debuff would be permanent. Leave `enforce_verification_debuff: false` unless you have working email delivery.

For a fully open server (anyone can sign up from the web with no purchase/verification penalties), set all three to `false`:

```js
// secretsandconfig/options.js
purchase_required: false,
enforce_purchase_debuff: false,
enforce_verification_debuff: false,
```

## Contributing

PRs are welcome! Please keep them **small and focused** — one fix or one feature per PR. Large PRs that touch many unrelated things are hard to review and likely to be rejected. If you're planning something big, open an issue or discuss it on Discord first.

## Discussion

Use the **#development** channel on Discord for questions and collaboration: https://discord.gg/hz25Kz9FsH

## Code Formatting

This project uses [Prettier](https://prettier.io/) for the game server (`node/` folder). If you use VSCode, install the recommended extensions — formatting happens automatically on save.

## License

[AdventureLandOnlyUse](LICENSE) — free for commercial use with attribution. See the license file for full terms.

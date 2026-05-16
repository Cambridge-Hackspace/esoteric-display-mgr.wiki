We use the following to prep a production environment for release.

## Building the Release

Run these in your cloned environment:

```bash
MIX_ENV=prod mix deps.get --prod-only  # get production dependencies
MIX_ENV=prod mix compile               # compile the production build
MIX_ENV=prod mix assets.deploy         # minify assets
MIX_ENV=prod mix release               # package the release
```

Of course, if you don't want to prepend `MIX_ENV=prod` to these commands, you can always
just set an environment variable e.g. `env MIX_ENV=prod`.

You can clean up these artifacts with the following:

```bash
mix phx.digest.clean --all
```

## Deployment

CI/CD pipelines are of course recommended for this sort of thing. Once you've gone through
the above steps, you'll find your deployment artifacts at `_build/prod/rel/esoteric_display_mgr`.

The first time you run this, you'll need a global secret for Phoenix. In an environment
with Phoenix installed already (you can probably do this over in your dev environment),
run the following:

```bash
mix phx.gen.secret
```

Save that string for later.

You'll want to make sure that your service user (yes! use a service user, ya amateur) has the
following environment variables set. Or, consider `direnv` or a more secure method to stash
your secrets.

```bash
PHX_SERVER=true                # yes please
PORT=4000                      # port number
PHX_HOST=localhost             # hostname
SECRET_KEY_BASE=<secret>       # which you should have generated previously
DATABASE_PATH=/path/to/db.sql  # should be a path to the database file in an isolated directory
```

## Database Prep

You'll need to instantiate the database the first time you use it. Within your production
working directory, execute the following:

```bash
bin/esoteric_display_mgr eval "EsotericDisplayMgr.Release.migrate()"
```

You should get some happy messages from Ecto.

## Execution

You can run the server in the foreground (great for testing!) with the following:

```bash
bin/server
```

Or, you can run the server in the background--which you should do in the long run.

```bash
bin/esoteric_display_mgr daemon
```








We use the following to prep a production environment for release.

## Building the Release

Run these in your cloned environment:

```bash
MIX_ENV=prod mix deps.get --only prod  # get production dependencies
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

### FreeBSD Installation

There are a few additional steps that may be necessary if you're planning to deploy this
to FreeBSD. Some compatibility changes have been pushed up already, but you'll still need
to tweak a few things. You _can_ try to use the `freebsd` folder in the source, which
will do some of this stuff--but I strongly recommend reviewing first.

First: you'll need to make sure that `tailwindcss` is explicitly installed on your machine,
as they are lame and don't build FreeBSD binaries themselves. Assuming you already have
Node.js installed, you'll need to `npm install -g @tailwindcss/cli@<version>`, where
`<version>` can be determined by checking the `config :tailwind` block in `config/config.exs`.

Second: make sure to install [graphics/vips](http://freshports.org/graphics/vips).

Third: you may need to ensure that `{:json_polyfill, "~> 0.2"}` is explicitly listed in your
`mix.exs` dependencies. I haven't really looked into why this is having issues, but at the
moment including this line in the compat release breaks builds on other OSes.

Finally: FreeBSD does not map IPv6 port allocations to IPv4 by default, for reasons. After
fighting Phoenix for a bit and failing to get it to bind to IPv4 directly, I've opted to
recommend just biting the bullet and enabling those mappings in FreeBSD. You can do this
immediately with `sysctl net.inet6.ip6.v6only=0` and you can persist it by appending
`net.inet6.ip6.v6only=0` to `/etc/sysctl.conf`.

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








Alright, so you're wanting to work on the project? Great! Here's what you need to know.
We're primarily using Elixir for this project. The BEAM was built for switching connections
and really, that's the bulk of this project. But we're also using Phoenix for some of the
web stuff. So, you need to have the following installed:
* Elixir 1.15 (at a minimum -- but use later versions at your own risk)
* Erlang/OTP 24 (though you can probably get away with using version 26)

You'll want to set this up the standard way -- which is as follows:
```bash
mix setup       # set up your environment
mix deps.get    # get your dependencies
mix compile     # compile the project
```

You can spin up a development server as well:
```bash
mix phx.server  # run the dev server
```

And you're off! Best of luck :)
## Installation

### Install from Hex.pm: ( _**Not supported yet!!!**_ )

```elixir
def deps do
  [
    {:ex_gremlin, "~> x.x.x}
  ]
end
```

### Install from GitHub:

```elixir
def deps do
  [
    {:ex_gremlin, git: "https://github.com/chaehb/ex_gremlin.git", tag: "master"}
  ]
end
```

## Configuration

config.exs : (or in your current config file)

```elixir
config :ex_gremlin, 
  pool: %{
    size: 8, # size of your connection pool
    max_overflow: 16 # maximum connections when connections overflow current pool size.
  },
  gremlin: %{
    host: "localhost",
    port: 8182,
    path: "/gremlin",
    secure: false, # whether use tls or not
    ping_delay: 0 # in milli-seconds ; if 0, no ping to gremlin server.
  }
```
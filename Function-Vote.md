Starts a vote event in server.

# Command

Starts a vote:

```
/nu vote [topic] [option1] [option2]
```

Vote for an option:

```
/nu vote [option ID]
```

# Config

In `config.yml`

```
vote:
  enable: true
  timeout: 1200
  max_options: 8
  broadcast_interval: -1
```

# Permission

`nu.vote` defaults to `true`.
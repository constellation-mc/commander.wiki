Events in Commander are points during gameplay when your [commands](https://github.com/constellation-mc/commander/wiki/Commands) will be invoked.

## Introduction to subscriptions

An event declaration in your subscription file is an identifier of the event you want to subscribe to. An event can accept additional parameters in the `parameters` block, but built-in events do not require them (right now).

```json
{
  "event": "commander:after_killed_by_other"
}
```

```json
{
  "event": "modid:custom_event",
  "parameters": {
  }
}
```

The subscription file can contain multiple subscriptions to different (or identical) events.

```json
{
  "events": [
    {
      "event": "commander:after_killed_by_other"
    },
    {
      "event": "commander:allow_damage"
    },
    {
      "event": "commander:player_attack/block"
    }
  ]
}
```

## Built-in events

Commander wraps most compatible fabric events under the `commander` namespace. "Return" here means the [cancel command](https://github.com/constellation-mc/commander/wiki/Commands#commandercancel)

Currently available events can be seen here: [EntityEvents](https://github.com/constellation-mc/commander/blob/main/src/main/java/me/melontini/commander/builtin/events/EntityEvents.java), [PlayerEvents](https://github.com/constellation-mc/commander/blob/main/src/main/java/me/melontini/commander/builtin/events/PlayerEvents.java), [ServerLifecycle](https://github.com/constellation-mc/commander/blob/main/src/main/java/me/melontini/commander/builtin/events/ServerLifecycle.java), [ServerTick](https://github.com/constellation-mc/commander/blob/main/src/main/java/me/melontini/commander/builtin/events/ServerTick.java)

TODO: Automatically generate event list.
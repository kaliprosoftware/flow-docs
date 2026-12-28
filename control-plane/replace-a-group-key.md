> **Control plane:** [Overview](README.md) • [Connect a data plane](connect-a-data-plane.md) • [Replace a group key](replace-a-group-key.md) • [Check a configuration](check-a-configuration.md) • [Configuration](configuration.md) • [Request counts](request-counts.md) • [API](api.md)

# Replace a group key

Give a data plane group a new key, for example because someone who knew the old one has left. Traffic is not affected, and every Flow connects again by itself.

> **Preview:** The control plane. See [Roadmap](../roadmap.md#control-plane).

It works because a group can have two keys at once: first both are valid, then only the new one. You need a control plane with at least one connected Flow, see [Connect a data plane](connect-a-data-plane.md).

## 1. Add the new key to the control plane

Create it:

```bash
openssl rand -hex 32
```

In the control plane's configuration, add it to the group, next to the old one:

```kdl
group "acme-production" {
    key "<the old key>"
    key "<the new key>"
}
```

Check the file, then restart the control plane:

```bash
flow-control-plane --config-kdl /etc/flow-control-plane/config.kdl --validate-configs
```

Every Flow connects again with the old key.

## 2. Give the new key to every Flow

On each Flow server, put the new key in the file that `group-key-file` names. Flow reads it again every 60 seconds, so you do not restart it. Its log then says:

```text
control plane: the group key changed, the next connection uses it
```

Wait for this line on every server before you go on.

If a Flow gets its key from the environment variable `FLOW_CONTROL_PLANE_GROUP_KEY` instead, restart it with the new key.

## 3. Remove the old key

Delete the old key from the control plane's configuration, check the file, and restart the control plane.

Every Flow now connects with the new key. On the page, all of them are in state Connected again within about a minute.

## If a Flow does not come back

Its log says `control plane: refused this data plane` with `Unauthenticated`: it still has the old key. Put the new key in its file. Flow uses it as soon as it reads the file, and it serves traffic all the time.

If the key has leaked, do not wait between the steps: the old key works until step 3 is done.

## Next steps

- [`groups`](configuration.md#groups): the rules for keys and group names
- [If a data plane does not connect](README.md#if-a-data-plane-does-not-connect)

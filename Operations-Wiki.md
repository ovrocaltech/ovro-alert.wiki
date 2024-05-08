# ovro-alert operations wiki

Here we describe how to operate and use clients for the ovro-alert sysetem.

## Protocol

The design is centered on the sender, or the source of alerts. Alerts are received and stored in a path named after the source.

Supported sources and their structure:

| path | type | args |
| ---  | ------- | ---- |
| /ligo | test/observation | GraceID, nsamp |
| /chime | test/observation | event_no, dm, position |
| /dsa  | test/observation | trigname, dm, position |
| /gcn  | test/observation | duration, position |

## Command relay

Sources of alerts are pushing events to the relay server, while responding observatories pull events out of the relay server. `relay_api.py` is a REST API that allows a `get` and `set` method for multiple paths. Services on the DSA-110 and OVRO-LWA private networks can poll the API for alerts.

Some alerts are supported by services that do not use the relay:
- CHIME/FRB alerts received and sent to slack directly.
- DSA-110 alerts sent to Swift/GUANO directly. See code at [dsa110-event](https://github.com/dsa110/dsa110-event/blob/main/event/cli.py#L145).


## Supporting material

- The system motivation and design are documented in the [README](https://github.com/ovrocaltech/ovro-alert/blob/main/README.md).
- The services are currently running on "major" (a.k.a. 131.215.200.144) under systemd.
- The relay server has [API documentation](http://131.215.200.144:8001/docs)
- A client can connect to the relay server by setting an environment variable `RELAY_KEY`. As a basic test that you can connect a client to the relay server, try:
```
> cl = alert_client.AlertClient("ligo")
> cl.get()
```


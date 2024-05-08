The ovro-alert wiki describes the operations of the system.

- The system motivation and design are documented in the [README](https://github.com/ovrocaltech/ovro-alert/blob/main/README.md).
- The services are currently running on "major" (a.k.a. 131.215.200.144) under systemd.
- The relay server has [API documentation](http://131.215.200.144:8001/docs)
- A client can connect to the relay server by setting an environment variable `RELAY_KEY`. As a basic test that you can connect a client to the relay server, try:
```
> cl = alert_client.AlertClient("ligo")
> cl.get()
```


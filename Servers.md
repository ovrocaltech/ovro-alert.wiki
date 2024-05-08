# major

Home to the relay server and alert receiver processes. They are currently run by `systemd`. The code is in `/home/claw/code/ovro-alert` and service files are in /etcd/systemd/system.

To manage them, log in to `131.215.200.144` ("major") and use `systemctl`. An example command to see the status (including recent logging) for the service `chime`:

```
> systemctl status chime

```


To run the gcn reciever:
```
python gcn-alert/gcn_receiver.py
```

To run the chime receiver:
```
twistd -n comet -v --subscribe chimefrb.physics.mcgill.ca --save-event --local-ivo ivo://caltech/comet_broker
```

To run the relay server:
```
uvicorn relay_api:app --reload --host 131.215.200.144 --port 8001
```

To run the LIGO receiver
```
python ligo-alert/gcn-buffer_trigger.py
```

To view logging information, load the screen session of interest.

# lwacalim10

This is home to the relay client with OVRO-LWA observing response code. The client is run by `pipeline` user under systemd. The systemd service file is at `/home/pipeline/.config/systemd/user/ovro-alert.service`.

To run it, activate the conda `deployment` environment and then:
```
python ovro_alert/lwa_alert_client.py
```

One can see the logging of the service by typing `journalctl --user-unit ovro-alert -n 10 -f`.

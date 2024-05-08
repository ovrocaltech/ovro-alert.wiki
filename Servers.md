# major

Home to the relay server and alert receiver processes. They are currently set up in screen sessions under the user "claw". The code is in `/home/claw/code/ovro-alert`.

To manage them, log in to `131.215.200.144` ("major") and:

```
> screen -ls
There are screens on:
	105145.gcn	(12/12/2023 04:22:40 PM)	(Detached)
	15042.chime	(09/25/2023 10:44:05 AM)	(Detached)
	14805.relay	(09/25/2023 10:37:28 AM)	(Detached)
	14663.ligo	(09/25/2023 10:36:38 AM)	(Detached)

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

## lwacalim10

This is home to the relay client with OVRO-LWA observing response code. The client is run by `pipeline` user under systemd. The systemd service file is at `/home/pipeline/.config/systemd/user/ovro-alert.service`.

To run it, activate the conda `deployment` environment and then:
```
python ovro_alert/lwa_alert_client.py
```

One can see the logging of the service by typing `journalctl --user-unit ovro-alert -n 10 -f`.

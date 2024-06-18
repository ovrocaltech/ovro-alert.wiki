# major

Home to the relay server and alert receiver processes. They are currently run by `systemd`. The code is in `/home/claw/code/ovro-alert` and service files are in /etcd/systemd/system.

To manage them, log in to `131.215.200.144` ("major") and use `systemctl`. An example command to see the status (including recent logging) for the service `chime`:

```
> systemctl status chime
   Loaded: loaded (/etc/systemd/system/chime.service; static; vendor preset: enabled)
   Active: active (running) since Wed 2024-05-08 16:35:06 EDT; 13min ago
 Main PID: 223226 (bash)
    Tasks: 34
   Memory: 55.0M
      CPU: 2.961s
   CGroup: /system.slice/chime.service
           ├─223226 /bin/bash -ec source /home/claw/anaconda3/bin/activate /home/claw/anaconda3/envs/py36 && twistd -n comet -v --subscribe chimefr
           └─223241 /home/claw/anaconda3/envs/py36/bin/python /home/claw/anaconda3/envs/py36/bin/twistd -n comet -v --subscribe chimefrb.physics.mc
```

The services are set to automatically restart after a failure. One can do that manually with root permissions:
```
sudo systemctl restart gcn
```

The services are named `chime`, `gcn`, `ligo`, and `relay`. The first three are receiver processes for event streams. The fourth is the relay server that holds and makes those messages available to clients.

## How they are run in services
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

## data server

We also use fastapi for a simple static file server that can be used to share data (e.g., HiPS images). This is run as other fastapi apps:

```
cd ovro-alert/ovro_alert
uvicorn static:app --reload --host 131.215.200.144 --port 8010
```

To access HiPS images, we need to reverse proxy HTTPS to the app running on HTTP. This is done with nginx, with entries in the config file such as
```
    listen 443 ssl ;     # managed by Certbot
    location /data {
             proxy_pass http://relay.deepsynoptic.org:8010;
             proxy_set_header Host $host;
             proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
    ssl_certificate /etc/letsencrypt/live/relay.deepsynoptic.org/fullchain.pem; # managed by Certbot
    ssl_certificate_key /etc/letsencrypt/live/relay.deepsynoptic.org/privkey.pem; # managed by Certbot
    include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
    ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot
```

Note that the reverse proxy needs to be set up on port 443 and 80. The `static.py` app uses CORSMiddleware to make the proxy work properly, too.

# lwacalim10

This is home to the relay client with OVRO-LWA observing response code. The client is run by `pipeline` user under systemd. The systemd service file is at `/home/pipeline/.config/systemd/user/ovro-alert.service`.

To run it, activate the conda `deployment` environment and then:
```
python ovro_alert/lwa_alert_client.py
```

One can see the logging of the service by typing `journalctl --user-unit ovro-alert -n 10 -f`.

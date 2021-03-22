1. Navigate to /etc/systemd/system
2. Create a session_open_group_server.service file with the following content:

```
[Unit]
Description=S Session Open Group Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
PIDFile=/run/session_open_group_server.pid
ExecStart=/home/root/session-open-group-server/target/release/session-open-group-server

[Install]
WantedBy=multi-user.target
```

Modify the `ExecStart` setting if needed.

3. Set permissions: `chmod 640 session_open_group_server.service`
4. Check the status: `systemctl status session_open_group_server.service`
5. Enable the service: `sudo systemctl enable session_open_group_server.service`
6. Start it: `sudo systemctl start session_open_group_server.service`
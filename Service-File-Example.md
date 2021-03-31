```
[Unit]
Description=Session Open Group Server
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
ExecStart=/root/session-open-group-server/target/release/session-open-group-server
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
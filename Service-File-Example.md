```
[Unit]
Description=Session Open Group Server
After=network-online.target
Wants=network-online.target
StartLimitInterval=0

[Service]
Type=simple
ExecStart=/root/session-open-group-server/target/release/session-open-group-server
WorkingDirectory=/root/session-open-group-server
Restart=on-failure
RestartSec=4

[Install]
WantedBy=multi-user.target
```
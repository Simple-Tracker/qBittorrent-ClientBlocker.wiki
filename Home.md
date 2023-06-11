Welcome to the qBittorrent-ClientBlocker wiki!

### Systemd
qBittorrent-ClientBlocker.service
```
[Unit]
Description=qBittorrent-ClientBlocker service
Wants=network-online.target
After=qbittorrent-nox.service

[Service]
Type=simple
Restart=always
PrivateTmp=false
User=root
ExecStart=/bin/sh -c "cd /root/qBCB && /root/qBCB/qBittorrent-ClientBlocker"

[Install]
WantedBy=multi-user.target
```
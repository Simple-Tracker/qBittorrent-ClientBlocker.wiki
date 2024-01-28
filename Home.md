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
User=%I
WorkingDirectory=/home/%I/.config/qBittorrent-ClientBlocker/
ExecStart=/usr/local/bin/qBittorrent-ClientBlocker -c /home/%I/.config/qBittorrent-ClientBlocker/config.json

[Install]
WantedBy=multi-user.target
```

qBittorrent-ClientBlocker(at).service (Replace (at) to @, Thanks @amefs [#9](https://github.com/Simple-Tracker/qBittorrent-ClientBlocker/issues/9))
```
[Unit]
Description=qBittorrent-ClientBlocker service
Wants=network-online.target
After=qbittorrent-nox.service

[Service]
Type=simple
Restart=always
User=%I
WorkingDirectory=/home/%I/.config/qBittorrent-ClientBlocker/
ExecStart=/usr/local/bin/qBittorrent-ClientBlocker -c /home/%I/.config/qBittorrent-ClientBlocker/config.json

[Install]
WantedBy=multi-user.target
```
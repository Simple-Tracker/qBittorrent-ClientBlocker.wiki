## Systemd
以下服务均假定程序位于 /usr/local/bin/qBittorrent-ClientBlocker 下.
### 普通服务
若以 Root 用户运行, 则:
1. 放入 /etc/systemd/system/ (全局系统服务) 下;
2. 重载 Systemd Daemon 以识别新服务: ```systemctl daemon-reload```;
3. 新建文件夹并修改配置 (若有需要): ```mkdir -p ~%u/.config/qBittorrent-ClientBlocker/```;
4. 启动服务: ```systemctl start qbittorrent-clientblocker.service```;
5. 为服务设置开机自启 (可选): ```systemctl enable qbittorrent-clientblocker.service```;

若以 普通 用户运行, 则:
1. 放入 /etc/systemd/user/ (全局用户服务) 或 ~/.local/share/systemd/user/ (单用户服务) 下;
2. 重载 Systemd Daemon 以识别新服务: ```systemctl --user daemon-reload```;
3. 新建文件夹并修改配置 (若有需要): ```mkdir -p ~%u/.config/qBittorrent-ClientBlocker/```;
4. 启动服务: ```systemctl --user start qbittorrent-clientblocker.service```;
5. 为服务设置开机自启 (可选): ```systemctl --user enable qbittorrent-clientblocker.service```;

qbittorrent-clientblocker.service  
```
[Unit]
Description=qBittorrent-ClientBlocker service
Wants=network-online.target
After=qbittorrent-nox.service

[Service]
Type=simple
Restart=always
ExecStart=/bin/sh -c "/usr/bin/cd ~%u/.config/qBittorrent-ClientBlocker/ && /usr/local/bin/qBittorrent-ClientBlocker"

[Install]
WantedBy=multi-user.target
```

### 实例化服务
1. 放入 /etc/systemd/system/ (全局系统服务) 下;
2. 重载 Systemd Daemon 以识别新服务: ```systemctl daemon-reload```;
3. 新建文件夹并修改配置 (若有需要): ```mkdir -p /etc/qBittorrent-ClientBlocker/实例名/```;
4. 启动服务: ```systemctl start qbittorrent-clientblocker@实例.service```;
5. 为服务设置开机自启 (可选): ```systemctl enable qbittorrent-clientblocker@实例.service```;

qbittorrent-clientblocker(at).service (替换 (at) 为 @)
```
[Unit]
Description=qBittorrent-ClientBlocker service
Wants=network-online.target
After=qbittorrent-nox.service

[Service]
Type=simple
Restart=always
User=%i
WorkingDirectory=/etc/qBittorrent-ClientBlocker/%i/
ExecStart=/usr/local/bin/qBittorrent-ClientBlocker

[Install]
WantedBy=multi-user.target
```

Thanks [@amefs](https://github.com/amefs) [#9](https://github.com/Simple-Tracker/qBittorrent-ClientBlocker/issues/9)
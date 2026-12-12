Problem:

Description: The cacheapp service should answer http://127.0.0.1:9090/ with CACHE OK, but it dies on startup.

Get the service healthy without removing that memory ceiling (the cacheapp systemd unit is left unchanged.)

Root (sudo) Access: True

Test: cacheapp is active, curl http://127.0.0.1:9090/ returns CACHE OK, and the cacheapp unit is left unchanged.

Solution:

a)
```
systemctl cat cacheapp
# /etc/systemd/system/cacheapp.service
[Unit]
Description=Havana off-heap cache service
After=network.target

[Service]
Type=simple
User=admin
Group=admin
WorkingDirectory=/opt/cacheapp
# -Xmx caps heap only; direct buffers in app.properties are off-heap
ExecStart=/usr/bin/java -Xmx64m -XX:MaxDirectMemorySize=64m -cp /opt/cacheapp CacheApp
MemoryMax=134217728
Restart=no
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

b)
```
cd /opt/cacheapp
cat app.properties
# Off-heap direct buffer budget (does NOT count toward -Xmx)
direct.buffer.mb=96
direct.buffer.chunks=4
listen.port=9090
```

c)
- edit `direct.buffer.mb` to `48` 
- restart systemd service

Time:
- Given 20m, solved in 2m02s.
- Clues not used.

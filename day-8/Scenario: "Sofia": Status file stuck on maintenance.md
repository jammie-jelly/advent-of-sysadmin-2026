Problem:

Description: Ops runs a oneshot unit status-fetch that should copy the live status page at http://127.0.0.1/ into /home/admin/site-status.txt.

The site itself looks fine, but the file still does not show the expected ALL SYSTEMS GO line. Fix the fetcher and re-run it so the file matches the page.

Root (sudo) Access: True

Test: /home/admin/site-status.txt contains ALL SYSTEMS GO.


Solution:

```
systemctl cat status-fetch
```
output:
```
# /etc/systemd/system/status-fetch.service
[Unit]
Description=Fetch Acme site status into site-status.txt
After=network.target nginx.service sofia-decoy.service
Wants=nginx.service sofia-decoy.service

[Service]
Type=oneshot
User=root
EnvironmentFile=-/etc/default/status-fetch
ExecStart=/usr/local/bin/status-fetch.sh

[Install]
WantedBy=multi-user.target
```

`curl http://127.0.0.1/` is returning undesired output because the unit's `EnvironmentFile` has `http_proxy` and `HTTP_PROXY` values which curl honors.

Fix:

... if curl `--noproxy '*'` -sS --max-time 5 -o "$TMP" http://127.0.0.1/; then ....


Time:
- Given 20m, solved in 7m,30s.
- No clues used.

Problem:

Description: After last night's crash, PostgreSQL (systemd unit bratislava-db) should be serving database bratislava on localhost, but clients cannot connect.

When the database is healthy, this returns ahoj:
sudo -u postgres psql -d bratislava -tAc "SELECT message FROM greeting"

Make that work again.

Root (sudo) Access: True


Solution:

Check systemd service logs:

```
admin@i-0a4b7c6936ce7d801:~$ systemctl status bratislava-db.service --no-pager
× bratislava-db.service - Bratislava PostgreSQL server
     Loaded: loaded (/etc/systemd/system/bratislava-db.service; enabled; preset: enabled)
     Active: failed (Result: exit-code) since Mon 2026-12-07 17:14:08 UTC; 36s ago
   Duration: 289ms
 Invocation: 7abdf2e625504f478fcae88052a18133
    Process: 756 ExecStartPre=/usr/bin/install -d -o postgres -g postgres -m 2775 /run/postgresql (code=exited, status=0/SUCCESS)
    Process: 778 ExecStart=/usr/lib/postgresql/17/bin/postgres -D /srv/bratislava/pgdata (code=exited, status=1/FAILURE)
   Main PID: 778 (code=exited, status=1/FAILURE)
   Mem peak: 15.2M
        CPU: 45ms

Dec 07 17:14:08 i-0a4b7c6936ce7d801 systemd[1]: Starting bratislava-db.service - Bratislava PostgreSQL server...
Dec 07 17:14:08 i-0a4b7c6936ce7d801 systemd[1]: Started bratislava-db.service - Bratislava PostgreSQL server.
Dec 07 17:14:08 i-0a4b7c6936ce7d801 postgres[778]: 2026-12-07 17:14:08.819 UTC [778] FATAL:  lock file "postmaster.pid" is empty
Dec 07 17:14:08 i-0a4b7c6936ce7d801 postgres[778]: 2026-12-07 17:14:08.819 UTC [778] HINT:  Either another server is starting, or the lock file is the remnant of a…artup crash.
Dec 07 17:14:08 i-0a4b7c6936ce7d801 systemd[1]: bratislava-db.service: Main process exited, code=exited, status=1/FAILURE
Dec 07 17:14:08 i-0a4b7c6936ce7d801 systemd[1]: bratislava-db.service: Failed with result 'exit-code'.
Hint: Some lines were ellipsized, use -l to show in full.
admin@i-0a4b7c6936ce7d801:~$ 
```

Note logline with `FATAL` mentioning empty lock file.
Remove the lock file:
```
sudo systemctl stop bratislava-db.service
```

```
sudo rm /srv/bratislava/pgdata/postmaster.pid
```

```
sudo systemctl start bratislava-db.service
```

Time:
- Given 20m, solved in 2m,20s.
- No clues used.

Problem:

Description: A small Go ledger service stores rows in SQLite at /opt/ledger/ledger.db. Concurrent goroutine writers often fail with database lock errors.

Probe: curl -s http://127.0.0.1:5001/stress?n=30
You want fail=0 (all inserts succeed). Source is /opt/ledger/main.go; after editing, run /opt/ledger/rebuild.sh (or go build + systemctl restart ledger).

NOTE: the SQLite driver for Go used in the ledger code is modernc.org/sqlite> . To connect to a database, the code is db, err := sql.Open("sqlite", dsnURI), where The dsnURI is a plain file name or a "file:" URI, either optionally followed by '?' and query parameters. This is used in line 23 of /opt/ledger/main.go .

Root (sudo) Access: True

Test: GET http://127.0.0.1:5001/stress?n=30 returns fail=0 and ok ≥ 25.


Solution:

- Force sqlite to use single connection for writes.
```
        db.SetMaxOpenConns(1)
        db.SetMaxIdleConns(1)
```

Time:
- Given 20m, Solved in 9m,30s.
- No clues used.

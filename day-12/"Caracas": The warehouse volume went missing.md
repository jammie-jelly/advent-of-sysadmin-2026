Problem:

Description: After last night's reboot the warehouse app data under /srv/appdata looks empty — inventory files that should be there are gone from the directory listing. Ops moved that tree onto a dedicated disk some time ago; the root filesystem itself still looks fine.

Bring the application data back so it is readable again at /srv/appdata. The fix must still work after a reboot (you do not need to reboot to prove it).

Root (sudo) Access: True

Test: /srv/appdata is mounted from the data volume (not just an empty directory on root), and /srv/appdata/inventory/stock.dat contains the line caracas-stock-ok.

Confirm with mount or findmnt /srv/appdata.

Solution:

- fstab file has typo:
```
Location	UUID ending
/etc/fstab	...a6d6e0
Actual disk	...a6d6ee
```

Time:
- Given 20m, solved in 6m09s.
- No clues used.

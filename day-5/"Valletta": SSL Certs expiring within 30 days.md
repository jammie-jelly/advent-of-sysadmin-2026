Problem:

Description: Your TLS inventory lives in /home/admin/certs/ (PEM files and a few non-cert decoys).

List every certificate that is already expired or will expire within the next 30 days. Write one name per line to /home/admin/expiring.txt (just the name).

A name may be the file basename (with or without .pem), or the certificate CN. Order does not matter; blank lines and extra spaces are fine.

Root (sudo) Access: True

Test: /home/admin/expiring.txt names exactly the certs in /home/admin/certs/ that fail a 30-day validity window (expired or expiring soon). Basename or CN accepted; order ignored.


Solution:

First dry run

```
for f in /home/admin/certs/*; do
    if ! openssl x509 -in "$f" -noout -checkend 2592000 2>/dev/null; then
        if openssl x509 -in "$f" -noout 2>/dev/null; then
            basename "$f"
        fi
    fi
done
Certificate will expire
api-edge.pem
Certificate will expire
billing-gw.pem
Certificate will not expire
Certificate will not expire
Certificate will expire
legacy-portal.pem
Certificate will not expire
Certificate will not expire
Certificate will expire
staging-web.pem
Certificate will expire
vpn-gw.pem
Certificate will not expire
```

Creating the verification file once dry run is confirmed

```
for f in /home/admin/certs/*; do
  openssl x509 -in "$f" -noout >/dev/null 2>&1 &&
  ! openssl x509 -in "$f" -noout -checkend 2592000 >/dev/null 2>&1 &&
  basename "$f"
done > /home/admin/expiring.txt
```


Time:
- Given 20m, solved in 4m,41s
- Clues not used

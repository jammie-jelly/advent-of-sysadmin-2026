Problem:

Description: The Basel Events catalog API on port :5000 should list events and serve a waitlist for event 1. Last night's 2.4 deploy added that waitlist; /events still works, but /events/1/waitlist does not.

Prod is MariaDB on :3306. Staging Postgres on :5432 uses the same migration versions. There is a short handover note in /home/admin/HANDOVER.txt. Do not drop the catalog databases.

Root (sudo) Access: True

Test: curl -s http://127.0.0.1:5000/events/1/waitlist returns JSON containing the fields email and notified.

The waitlist table exists with a notified column in both the MariaDB and Postgres catalog databases.



Solution:

Basel Events API — Waitlist Migration Fix
Problem
The /events/1/waitlist endpoint returned an error because the waitlist migration (V5) failed on both database engines.

Root causes:
- Both V5 migration scripts inserted event_id = 99, but that event did not exist.
- The migration scripts did not include the notified column required by the API.
- MariaDB retained an incomplete waitlist table and recorded V5 as failed.
- PostgreSQL rolled back V5 completely.
Steps performed
1. Inspect migration status
sudo /opt/flyway/flyway -configFiles=/opt/catalog/flyway-mysql.conf info
sudo /opt/flyway/flyway -configFiles=/opt/catalog/flyway-pg.conf info

MariaDB showed V5 as failed. PostgreSQL showed V5 as pending.
2. Inspect migration logs
sudo journalctl -u catalog-migrate.service --no-pager -n 150

This identified the PostgreSQL foreign-key violation involving event ID 99.
3. Inspect both V5 migration scripts
sudo cat /opt/catalog/sql/mysql/V5__waitlist.sql
sudo cat /opt/catalog/sql/postgres/V5__waitlist.sql

Both contained the invalid insert.
4. Inspect MariaDB waitlist table
sudo mariadb catalog -e "SHOW CREATE TABLE waitlist; SELECT * FROM waitlist; SELECT id FROM events ORDER BY id;"

Confirmed the incomplete table existed and contained no records.
5. Inspect Flyway migration history
MariaDB:
sudo mariadb catalog -e "SELECT installed_rank, version, description, script, success FROM flyway_schema_history ORDER BY installed_rank;"

PostgreSQL:
sudo -u postgres psql -d catalog -c "SELECT installed_rank, version, description, script, success FROM flyway_schema_history ORDER BY installed_rank;"

Confirmed MariaDB had a failed V5 record, while PostgreSQL had no V5 record.
6. Inspect API requirements
sudo grep -Rni -E 'waitlist|notified' /opt/catalog --exclude='V5__waitlist.sql'
sudo sed -n '45,80p' /opt/catalog/app.py

Confirmed the API queries:
SELECT id, event_id, email, notified
FROM waitlist
WHERE event_id=%s
ORDER BY id

7. Back up both migration scripts
sudo cp -p /opt/catalog/sql/mysql/V5__waitlist.sql /opt/catalog/sql/mysql/V5__waitlist.sql.bak
sudo cp -p /opt/catalog/sql/postgres/V5__waitlist.sql /opt/catalog/sql/postgres/V5__waitlist.sql.bak

8. Correct the MariaDB migration
File: /opt/catalog/sql/mysql/V5__waitlist.sql
CREATE TABLE waitlist (
  id INT PRIMARY KEY AUTO_INCREMENT,
  event_id INT NOT NULL,
  email VARCHAR(255) NOT NULL,
  notified BOOLEAN NOT NULL DEFAULT FALSE,
  CONSTRAINT fk_waitlist_event FOREIGN KEY (event_id) REFERENCES events(id)
) ENGINE=InnoDB;

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');

9. Correct the PostgreSQL migration
File: /opt/catalog/sql/postgres/V5__waitlist.sql
CREATE TABLE waitlist (
  id SERIAL PRIMARY KEY,
  event_id INT NOT NULL REFERENCES events(id),
  email VARCHAR(255) NOT NULL,
  notified BOOLEAN NOT NULL DEFAULT FALSE
);

INSERT INTO waitlist (event_id, email) VALUES (1, 'qa@example.com');

The corrections:
- Added notified BOOLEAN NOT NULL DEFAULT FALSE.
- Removed the invalid event ID 99 insert.
- Preserved the valid QA entry for event ID 1.
10. Remove the incomplete MariaDB table
sudo mariadb catalog -e "DROP TABLE waitlist;"

This was safe because we had verified the table contained zero rows.
11. Repair MariaDB Flyway history
sudo /opt/flyway/flyway -configFiles=/opt/catalog/flyway-mysql.conf repair

This cleared the failed V5 migration record.
12. Run MariaDB migration
sudo /opt/flyway/flyway -configFiles=/opt/catalog/flyway-mysql.conf migrate

13. Run PostgreSQL migration
sudo /opt/flyway/flyway -configFiles=/opt/catalog/flyway-pg.conf migrate

Both databases successfully applied V5.
14. Verify MariaDB
sudo mariadb catalog -e "SHOW COLUMNS FROM waitlist; SELECT id,event_id,email,notified FROM waitlist;"

15. Verify PostgreSQL
sudo -u postgres psql -d catalog -c "\d+ waitlist" -c "SELECT id,event_id,email,notified FROM waitlist;"

Confirmed both databases had the expected waitlist schema and QA record.
16. Restart the API
sudo systemctl restart catalog.service

Check service status:
sudo systemctl --no-pager --full status catalog.service

17. Perform final acceptance test
curl -sS http://127.0.0.1:5000/events/1/waitlist

Expected response structure:
{
  "event_id": 1,
  "entries": [
    {
      "id": 1,
      "event_id": 1,
      "email": "qa@example.com",
      "notified": 0
    }
  ]
}

Final result
(Resolved)
- MariaDB migration V5 successful.
- PostgreSQL migration V5 successful.
- Both databases have the waitlist table.
- Both tables contain the notified column.
- Invalid foreign-key seed data removed.
- API waitlist endpoint working.
- Existing catalog databases preserved.
Important: The fix was performed through Flyway migrations and targeted database repair—not by dropping or recreating either catalog database.


Time:
- Given 20m, solved in 16m,7s.
- No clues used, however ChatGPT was used to complete challenge.

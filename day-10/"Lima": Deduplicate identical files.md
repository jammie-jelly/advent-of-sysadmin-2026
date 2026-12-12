Problem:

Description: Under /home/admin/data there are many byte-identical files left over from messy exports and archives (same content, different paths and names). They currently each have their own inode and waste space.

Deduplicate the tree so identical files share storage via hard links, while keeping every existing path and its contents. Unique files must stay as they are.

jdupes and fdupes are installed.

Root (sudo) Access: True

Test: Every file under /home/admin/data is unchanged in path and content, and identical contents share a single inode (hard-linked).


Solution:

```
jdupes -rL /home/admin/data
```

Time:
- Given 20m, solved in 2m45s.
- No clues used.

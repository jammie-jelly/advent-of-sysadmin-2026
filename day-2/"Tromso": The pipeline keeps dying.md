Problem:

Description: Your CI job on this host is /home/admin/pipeline/run-pipeline. It should print pipeline completed and leave /home/admin/pipeline/out/DONE. Instead it is terminated before it finishes.

Something on the box is sending it a fatal signal. There are many maintenance helpers and watchdogs running; most of them look guilty. Find the real culprit, stop it permanently (survive reboot), and make the pipeline succeed.

NOTE: Do not replace or patch run-pipeline itself — the checker verifies its checksum.

You can run more than one shell session at the same time by clicking again the "Open the Server Terminal in a New Window" button.

Root (sudo) Access: True

Test: /home/admin/pipeline/run-pipeline prints pipeline completed and creates /home/admin/pipeline/out/DONE. The binary checksum is unchanged. The fix still works after reboot.

Solution:
Attempt 1:
- Fail.
- Solution required finding the process that killed any run of /home/admin/pipeline/run-pipeline.

Time:
Attempt 1:
- Ran out.
- Clues did not help.

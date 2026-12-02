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

Attempt 2:
- Clicked on all the clues and fed them to ChatGPT
- These are the steps to finding the culprit:

```
  Run the pipeline:
/home/admin/pipeline/run-pipeline

Inspect the tracepoint fields:
sudo bpftrace -lv 'tracepoint:signal:signal_generate'

Start the sender tracing:
sudo bpftrace -e 'tracepoint:signal:signal_generate /args->sig==9 && args->comm=="run-pipeline"/{printf("sender %s[%d] ppid %d\n",comm,pid,curtask->real_parent->tgid);}'

Run the pipeline again in another terminal.

Identify the sender's parent:
ps -p <PPID> -o pid,cmd


Identify its systemd unit:
systemctl status <PID>

Disable the responsible durable unit:
sudo systemctl disable --now <unit-name>

Confirm the pipeline survives:
/home/admin/pipeline/run-pipeline
```

Time:

Attempt 1:
- Ran out.
- Clues did not help.

Attempt 2:
- Given 20m, solved in 2m57s!
- Used all the clues.


Notes:

- I didn't know what `bpftrace` does but this scenario is designated hard for a reason. 

- Gist seems to be monitor the activity during the kill to catch the perp in action. 

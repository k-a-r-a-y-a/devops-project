## LINUX LABS
- 
--Part 1 — Find Command
Located all .log files using find . -name "*.log"

Used find -type f to filter files only

Combined find with -exec for batch operations

--Part 6 — XARGS
Created loglist.txt containing app.log, auth.log, system.log

Processed multiple files with cat loglist.txt | xargs grep "ERROR"

Used xargs with -n 1 and -I {} for file iteration

## advanced challenge

-Disk issues: Checked with df -h and du -sh

-Failed logins: Extracted from auth.log using grep and awk

-Error counts: Counted ERROR entries across all logs

-Log locations: Found all .log files in project

-System health: Summarized with uptime, memory, and disk metrics

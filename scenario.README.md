## scenarios (file management)
--- 1
use the mv command with the structure,,,
{mv file-name /home/ubuntu/projects}

--- 2
use the mkdir command with {} to define sub-directories i.e, nested directories
mkdir -p {logs, scripts, backups}

--- 3
to locate the file:

- (i)  run df -h to see disk usage 
- (ii) run df -h | awk '$2 > 2G' - for files above 2GB 
- (iii)run df -h | sort -k2 -n -r -h
this command sorts the output of df -h according to column 2(disk usage) in reverse order(-r) highest to lowest

copying the file to backup directory
use command cp
{ cp /file-path/ /backup directory/}

deleting the original
use command rm to remove the file with option (-r) to delete recursively
{rm -r /file-name/}

## file viewing $ management scenarios
--- 4
viewing latest logs from /var/log/app.log
use cat to view the file and pipe it with tail to see the 10 latest logs
{cat /var/log/app.log | tail}

to continously monitor latest logs, use the tail command with option -f for continous monitoring
{tail -f /var/log/app.log}

--- 5
use the grep command to search for "ERROR" in the log file
{grep -i "error" /var/log/app.log}
alternatively;
{cat /var/log/app.log | grep -i "error"}

--- 6
to interact with large files through scrolling capability use the less command
{less config-file.conf}

## permissions $ ownership scenarios
--- 7
if a deployment script fails with permission denied :
- check the permissions allocated to the file
{ls -la deploy.sh}
- make the file excecutable
{chmod +x deploy.sh}
- if still failing check ownership
use sudo {sudo chmod +x deploy.sh}

--- 8
allow only owner to read write and excecute a file use:
{chmod 700 file-name}
--- 9
change file ownership to from another user to ubuntu use:
{chown ubuntu file-name}
--- 10
it is dangerous to give everyone write access to sensitive files because unauthorized changes can be made affecting integrity of the sensitive file

## process management scenarios
--- 11 
to identify processes use : {ps aux}

--- 12
to stop a background process;
- first identify the process id using;
{ps aux | grep process-name}
- then use command kill with process id
{kill %id}

--- 13
checking running processes show what is consuming valuable resources like memory causing the server to choke
--- 14
use command {jobs} to see running background processes

## network and connectivity scenarios
--- 15
to check for connectivity to the internet we use the ping command
{ping 8.8.4.4} - this checks if we can reach google from the vm

--- 16
to know the server's ip address we run the command {ifconfig}
{ifconfig -a} -this displays network info like ip addresses both v4 and v6, the physical address and all network interfaces.
--- 17
to check for listening ports we use command {ss} or {netstat}
to check for port 80 specifically we can pipe ss with grep
{ss | grep "80"}
--- 18
to troubleshoot DNS we use nslookup

## SSH and remote access scenarios
--- 19
to remotely manage a linux server from windows we would SSH into the server using:
{SSH} -{ssh server@ip address} or use ssh keys {ssh -i key.pem server@ip address}
--- 20
to transfer backup file to a remote server we use command scp
{scp backup.tar.gz server@ip address:/path/to/destination/}

## BONUS QUESTIONS
--- 21
linux being an open source and free os is suitable for running on thousands of instances at no cost
linux is highly customizable making it easy to modify to suit your needs
linux is a minimal os making it lightweight and can also install only what is needed thus consuming minimal resources

--- 22
chmod 775
- this gives the owner(7) read-4, write-2 and excecute-1
- gives the group users(5) read-4 and excecute-1
- gives others(5) read-4 and excecute-1
chmod 644
- this gives the owner(6) read-4 and write-2 
- gives the groups users(4) read-4 only
- gives others(4) read-4 only

--- 23
running chmod +x on a script makes it excecutable otherwise it is treated as a normal text file

--- 24
secure shell(ssh) is considered more secure than other remote access methods like telnet because it implements encryption for the data being transmited by default

--- 25
container share the same host kernel thus one rogue process can affect all other containers
orchestrators like kubernetes need to know process health so as to make various decisions like restarts and termination
Containers share host kernel without full virtualization isolation – a single container consuming 100% CPU starves all other containers on the same node

 
 


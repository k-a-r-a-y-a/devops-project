## LINUX EXERCISES
- project structure as shown ...

devops-project/
├── backups/ # Backup copies of configuration files
│ └── app.conf
├── configs/ # Application configuration files
│ └── app.conf
├── logs/ # Application log files
│ └── app.log
├── scripts/ # Deployment and automation scripts
│ └── deploy.sh
├── temp/ # Temporary files directory
└── README.md # Project documentation
added sample content to all files for github initialization

## learnt about permissions:
4=read, 2=write, 1=excecute so:

5=4+1 (read + excecute)
7=4+2+1 (read + write + excecute)
6=4+2 (read + write)

for : 755
owner = 7 (read, write, excecute )
group = 5 (read, excecute)
others = 5 (read, write)

for : 644
owner = 6 (read, write)
group = 4 (read)
others = 4 (read)

for: 600
owner = 6 (read, write)
group = 0 (no permissions)
others = 0 (no permissions)

## used  "IFCONFIG" for network information
## used "ping 8.8.8.8" to test for internet connectivity

## ON TASK 17: (SSH & SCP)
used google cloud vm (e2Micro) instead of an aws instance due to the lack of console access for aws from my aws educate account

# VM created with:
- Name: mks-files
- Region: us-central1
- Zone: us-central1-a
- Boot disk: Ubuntu 22.04 LTS
- Firewall: Allow SSH (port 22)

Proof of work (screenshots) attached
 


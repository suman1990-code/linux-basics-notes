# linux-basics-notes
Beginner-friendly Linux commands and real-world notes for DevOps, Docker, and Kubernetes learning.
### What is Linux?
Linux is an "open sources operating system" widely used in:
- Servers
- Cloud Platforms (AWS,AZURE,GCP)
- Docker containers
- Kubernetes clusters
**Fact:** Around 90% of production servers run on Linux.

### Linux file system structure
| Directory     |Purpose           |Real Use                |
|---------------|-------------------|------------------------|
| /             | Root              | Everything starts here |
| /home         | User files        |   Your code & Projects |
| /etc          | Config file       |  App and system config |
| /var          | Logs & Data       | App logs               |
| /bin          | Commands          |  ls,cp,mv              |
| /usr          |  Installed apps   |  Docker,Java           |
| /tmp          | Temporary file    |  Cache                 |

### Basic Navigation Command
```bash
pwd      # show current directory
ls       # lists of file
ls -l    # detailed list of file
ls -a    # show hidden fies
cd       # change directory/folder
cd ..    # move back from the current directory
cd ~     # home directory

### File and Directory operations
Create
bash
  touch file.txt
  mkdir myfolder
  mkdir -p app/logs
Copy
bash
  cp file.txt backup.txt
  cp -r app app_backup
Move/Rename
bash
  mv old.txt new.txt
  mv file.txt /home/user/
Delete
bash
  rm file.txt
  rm -r folder
# Note:# "rm -rf" permanently delete files.

### Viewing file content
bash
 cat file.txt      # view entire file
 less file.txt     # scrollevel view
 head file.txt     # first 10 lines
 tail file.txt     # last 10 lines
 tail -f app.log   # live log monitoring

### Search & Filter
bash
 grep "error" app.log
 find /home -name "*app.log"

### Permission & Ownership
#### permission format
-rwxr-xr--
| Symbol    | Meaning |
| r         | read    |
| w         | write   |
| X         | execute |
#### change permission
    chmod 755 script.sh
    chmod +x deploy.sh
#### change owner
    chown user:group file.txt

### Users & Groups
bash
  whiami
  id
  sudo    # admin previledge

### Process management
bash
  ps
  ps -ef
  top
  kill PID # killing stuck services

### Disk and Memory
bash
  df -kh    # disk usages during server health monitoring
  free -m   # memory usages during server health monitoring
  du -sh    # h stands for human-readable

### Networking Basics
bash
  ip -a
  netstat -tuln
  curl http://localhost:8080      # API testing
  wget https://file.com/app.zip   # download files
  ping google.com

### Environment variables
bash
  export DB_HOST=localhost   # Docker and Kubernetes configs
  echo $DB_HOST

### Package Management
Ubuntu/Debian
bash
  sudo apt update
  sudo apt install docker.io
RedHat/CentOS
bash
  yum install docker

### Real world Linux scenario
## scenario-1: App Log Check
bash
  cd /var/log
  ls
  tail -f app.log
## scenario-2: Free Disk Space
bash
  df -h
  rm old_logs.log
## scenario-3: Run Deployment Script
bash
  chmod +x deployment.sh
  ./deployment.sh

### Important Linux command for DevOps
| Command       | Why                |
| ls            | list files         |
| cd            | navigate to current directory |
| grep          | search logs        |
| tail -f       | live logs          |
| chmod         | permissions        |
| ps/top        | processes          |
| curl          | API Testing        |


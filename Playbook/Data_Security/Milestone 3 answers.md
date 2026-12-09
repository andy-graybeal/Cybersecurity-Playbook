# Part 1 - Feedback from M2
Guidebook instructions:
>what the feedback said, what you changed, and the evidence of the change.

Feedback from Milestone 2
>Your Linux storage diagnosis was well documented. You showed the UUID mismatch and verified that the corrected mount survived a reboot. For the share tests, explain how local NTFS Modify access to Working differs from read-only access through Published. In the AI section, name the specific service, disk, and port results you independently checked.

#### A. In the Share Tests section:
**What the feedback said:**
Explain how local NTFS Modify access to Working differs from read-only access through Published.

**Response:**
Some bits of information to get out of the way:

This example is going to focus on Windows, but SMB is available in Linux by installing the Samba software suite.

NTFS permissions are set on the folders, and Windows checks the user’s account and group memberships against them.  A user that has write access to one folder doesn't necessarily have access to write to any other folders.

There are many ways to access files and folders, but in this example we will be accessing these in two different ways. The first way is directly with the filesystem and the second is through an SMB share.  What differs is the pathway we take to access these.  Direct filesystem access uses a drive-letter path, such as `C:\CourseLab\Working`.  SMB share access uses a UNC path, such as `\\localhost\Published`.

Okay, now that those bits are out of the way, lets get back to explaining how NTFS Modify access to the `C:\CourseLab\Working` folder differs from read-only access through the `\\localhost\Published` share.

`C:\CourseLab\Working`  has the **Modify** permission set for the `M1-Operators` group.
**Modify** has these abilities: **Read**, **Read & Execute**, **List Folder Contents**, **Write**, and **Delete**.

`C:\CourseLab\Published` has the **Read and Execute** permission set for the `M1-Readers` group.
**Read and Execute** has these abilities: **Read, List Folder Contents**, **Execute**.

The `C:\CourseLab\Published` directory happens to also be configured as SMB share .  It's shared pathway is `\\localhost\Published`

In order for an SMB share to be accessed, it needs two things to be aligned: it's underlying filesystem permission and the share permissions.

The `\\localhost\Published` SMB share has the **read** permission set for the `M1-Readers` group.  

`m1operator` belongs to both `M1-Operators` and `M1-Readers` groups.

To summarize: 
The group `M1-Operators` has NTFS **Modify** access to `C:\CourseLab\Working`
The group `M1-Readers` has NTFS **ReadAndExecute** access to `C:\CourseLab\Published` _and_ **Read** access to `\\localhost\Published`.

Now, because `m1operator` belongs to `M1-Readers` that user can read in `\\localhost\Published` but not write. 
And Because `m1operator` belongs to `M1-Operators` that user can read and write in `C:\CourseLab\Working.`

#### B. In the AI Section:
**What the feedback said:** 
Name the specific service, disk and port results that were independently checked.

**What needs changed**
In Linux I should have checked nginx and sshd, port 80 and port 22 and that there was free space on / and /srv

In Windows I should have checked the W3SVC, SMB and port 80 and 445 are running and the free space on C: and D:


**And Evidence of that change**
#### LINUX
My Linux script output:
```
[ec2-user@ip-172-31-31-229 ~]$ ./m2_health.sh
=== Service status ===
nginx: running
sshd: running
=== Free space ===
Filesystem Size Used Avail Use% Mounted on
/dev/nvme0n1p1 8.0G 1.7G 6.3G 22% /
/dev/nvme1n1 960M 40M 921M 5% /srv/data
=== Listening TCP ports ===
State Recv-Q Send-Q Local Address:Port
Peer Address:Port
LISTEN 0 511 0.0.0.0:80
0.0.0.0:*
LISTEN 0 128 0.0.0.0:22
0.0.0.0:*
LISTEN 0 511 [::]:80
[::]:*
LISTEN 0 128 [::]:22
[::]:*
[ec2-user@ip-172-31-31-229 ~]$ id; hostname; date
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-
journal) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
ip-172-31-31-229.ec2.internal
Fri Nov 20 18:47:23 UTC 2026
[ec2-user@ip-172-31-31-229 ~]$
```

**My manual checks:**
**Service check**
Here I'm checking the status of nginx and sshd
```
[ec2-user@ip-172-31-31-229 ~]$ systemctl status nginx sshd --no-pager
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
     Active: active (running) since Mon 2026-12-07 21:23:22 UTC; 5min ago
    Process: 1977 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 1982 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 2004 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 2007 (nginx)
      Tasks: 3 (limit: 1057)
     Memory: 7.0M
        CPU: 84ms
     CGroup: /system.slice/nginx.service
             ├─2007 "nginx: master process /usr/sbin/nginx"
             ├─2008 "nginx: worker process"
             └─2009 "nginx: worker process"

Dec 07 21:23:22 ip-172-31-31-229.ec2.internal systemd[1]: Starting nginx.servi…..
Dec 07 21:23:22 ip-172-31-31-229.ec2.internal nginx[1982]: nginx: the configur…ok
Dec 07 21:23:22 ip-172-31-31-229.ec2.internal nginx[1982]: nginx: configuratio…ul
Dec 07 21:23:22 ip-172-31-31-229.ec2.internal systemd[1]: Started nginx.servic…r.

● sshd.service - OpenSSH server daemon
     Loaded: loaded (/usr/lib/systemd/system/sshd.service; enabled; preset: enabled)
     Active: active (running) since Mon 2026-12-07 21:23:22 UTC; 5min ago
       Docs: man:sshd(8)
             man:sshd_config(5)
   Main PID: 1980 (sshd)
      Tasks: 1 (limit: 1057)
     Memory: 6.1M
        CPU: 71ms
     CGroup: /system.slice/sshd.service
             └─1980 "sshd: /usr/sbin/sshd -D [listener] 0 of 10-100 startups"

Dec 07 21:23:22 ip-172-31-31-229.ec2.internal systemd[1]: Starting sshd.servic…..
Dec 07 21:23:22 ip-172-31-31-229.ec2.internal sshd[1980]: Server listening on …2.
Dec 07 21:23:22 ip-172-31-31-229.ec2.internal systemd[1]: Started sshd.service…n.
Dec 07 21:23:22 ip-172-31-31-229.ec2.internal sshd[1980]: Server listening on …2.
Dec 07 21:26:50 ip-172-31-31-229.ec2.internal sshd-session[2185]: Accepted publ…Q
Dec 07 21:26:50 ip-172-31-31-229.ec2.internal sshd-session[2185]: pam_unix(sshd…)
Hint: Some lines were ellipsized, use -l to show in full.
[ec2-user@ip-172-31-31-229 ~]$ 
```
From this we can see that both services are running.

**Port Checks**
Let's see if their respective ports are listening:
```
[ec2-user@ip-172-31-31-229 ~]$ sudo ss -ltnp '( sport = :80 or sport = :22 )'
State       Recv-Q      Send-Q             Local Address:Port             Peer Address:Port      Process                                                                                          
LISTEN      0           511                      0.0.0.0:80                    0.0.0.0:*          users:(("nginx",pid=2009,fd=8),("nginx",pid=2008,fd=8),("nginx",pid=2007,fd=8))                 
LISTEN      0           128                      0.0.0.0:22                    0.0.0.0:*          users:(("sshd",pid=1980,fd=7))                                                                  
LISTEN      0           511                         [::]:80                       [::]:*          users:(("nginx",pid=2009,fd=9),("nginx",pid=2008,fd=9),("nginx",pid=2007,fd=9))                 
LISTEN      0           128                         [::]:22                       [::]:*          users:(("sshd",pid=1980,fd=8))                                                                  
[ec2-user@ip-172-31-31-229 ~]$ 
```
From this we can see that both port 80 and 22 are listening.  I happened to be logged in to SSH while I'm doing these tests, so that's kind of redundant, but for the sake of pedantry, this is the proof.

**Drive space check**
First we check to see if that spare drive is mounted with: `findmnt /srv/data`
```
[ec2-user@ip-172-31-31-229 ~]$ findmnt /srv/data
TARGET    SOURCE       FSTYPE OPTIONS
/srv/data /dev/nvme1n1 xfs    rw,relatime,seclabel,inode64,logbufs=8,logbsize=32k,sunit=8,swidth=8,noquota
[ec2-user@ip-172-31-31-229 ~]$ 

```
We see here that our drive is mounted.

Next we check the drive space with: `df -h / /srv/data`
```
[ec2-user@ip-172-31-31-229 ~]$ df -h / /srv/data
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  2.4G  5.6G  31% /
/dev/nvme1n1    960M   40M  921M   5% /srv/data
[ec2-user@ip-172-31-31-229 ~]$ 
```
We can see that we are not above 90% usage.

#### WINDOWS
My Windows Health check script output:
```
PS C:\Users\Administrator> powershell -ExecutionPolicy Bypass -File .\m2_health.ps1
=== Service status ===
W3SVC: Running
LanmanServer: Running
=== Free space on each volume ===
DriveLetter FileSystemLabel FileSystem SizeGB FreeGB
----------- --------------- ---------- ------ ------
C NTFS 30 9.7
D Data NTFS 0.98 0.97
=== Listening TCP ports ===
LocalAddress LocalPort
------------ ---------
:: 80
:: 135
0.0.0.0 135
172.31.28.61 139
:: 445
:: 3389
0.0.0.0 3389
:: 5985
:: 47001
:: 49664
0.0.0.0 49664
:: 49665
0.0.0.0 49665
:: 49666
0.0.0.0 49666
:: 49667
0.0.0.0 49667
:: 49668
0.0.0.0 49668
:: 49669
0.0.0.0 49669
:: 49671
0.0.0.0 49671
```
**My manual checks:**
**Service Check**
Here we check the services, the W3SVC (the web) and the LanmanServer (the share)
```
PS C:\Users\Administrator> Get-Service W3SVC, LanmanServer | Select-Object Name, Status

Name          Status
----          ------
LanmanServer Running
W3SVC        Running


PS C:\Users\Administrator>
```
We can see both the services are running that need to be.

**Port Check**
Lets make sure that the ports are listening
```
PS C:\Users\Administrator> Get-NetTCPConnection -State Listen |
>>     Where-Object { $_.LocalPort -in 80, 445 } |
>>     Select-Object LocalAddress, LocalPort, State

LocalAddress LocalPort  State
------------ ---------  -----
::                 445 Listen
::                  80 Listen


PS C:\Users\Administrator>
```
Alright, we got both ports 80 (web) and 445 (smb) listening.  Good deal.

**Drive space check**
And here we are checking the drive space
```
PS C:\Users\Administrator> Get-Volume -DriveLetter C,D |
>>     Select-Object DriveLetter, FileSystemLabel,
>>         @{Name='FreeGB';Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}},
>>         @{Name='FreePercent';Expression={[math]::Round(100 * $_.SizeRemaining / $_.Size, 1)}}

DriveLetter FileSystemLabel FreeGB FreePercent
----------- --------------- ------ -----------
          C                  11.49        38.3
          D Data              0.97        98.6


PS C:\Users\Administrator>
```
Here we see that we have plenty of free space on both drives.




# Part 2 - Create an S3 bucket for backups
Accomplished on AWS, no screenshots taken.

# Part 3 - Grant access to S3 from both servers
### Step 3. Check the role, along with the "Proof" line.

#### LINUX
To check the role we run: `aws sts get-caller-identity`
```
[ec2-user@ip-172-31-31-229 ~]$ aws sts get-caller-identity
{
    "UserId": "AROA47CRVA73NWHJLIDPD:i-04285ab7f5e2e0a15",
    "Account": "891376961526",
    "Arn": "arn:aws:sts::891376961526:assumed-role/LabRole/i-04285ab7f5e2e0a15"
}
[ec2-user@ip-172-31-31-229 ~]$ id; hostname; date
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
ip-172-31-31-229.ec2.internal
Mon Nov 30 17:13:59 UTC 2026
[ec2-user@ip-172-31-31-229 ~]$ 

```
And as expected, an Arn that contains an assumed role: 
`"Arn": "arn:aws:sts::891376961526:assumed-role/LabRole/i-04285ab7f5e2e0a15"`

### Step 4. Check the role in Windows; along with a "Proof" line
#### WINDOWS
To check the role here we run the command: `Get-STSCallerIdentity`
```
PS C:\Users\Administrator> whoami; hostname; Get-Date
ec2amaz-toecnjs\administrator
EC2AMAZ-TOECNJS

Monday, November 30, 2026 5:19:38 PM


PS C:\Users\Administrator> Get-STSCallerIdentity

Account      Arn                                                                UserId
-------      ---                                                                ------
891376961526 arn:aws:sts::891376961526:assumed-role/LabRole/i-0b373cb9fcf35f4c2 AROA47CRVA73NWHJLIDPD:i-0b373cb9fcf35f4c2


PS C:\Users\Administrator>
```
And again, as expected but with Windows this time, we get an Arn that contains an assumed role: 
`arn:aws:sts::891376961526:assumed-role/LabRole/i-0b373cb9fcf35f4c2 AROA47CRVA73NWHJLIDPD:i-0b373cb9fcf35f4c2`


# Part 4 - Backup both cloud servers

### Step 1 - `cp` courselab folder to the S3 Bucket space

#### LINUX BACKUP
```
[ec2-user@ip-172-31-31-229 ~]$ sudo aws s3 cp /srv/courselab s3://graybeal-net2220-backup-4321/linux/ --recursive
upload: ../../srv/courselab/working/draft.txt to s3://graybeal-net2220-backup-4321/linux/working/draft.txt
upload: ../../srv/courselab/published/notice.txt to s3://graybeal-net2220-backup-4321/linux/published/notice.txt
[ec2-user@ip-172-31-31-229 ~]$ 
```
Each `upload` line tells us it wrote both the `draft.txt` and the `notice.txt` to the S3 Space.

### Step 2 - `Write-S3Object` courselab folder to the S3 Bucket space

#### WINDOWS BACKUP
```
PS C:\Users\Administrator> Write-S3Object -Bucketname graybeal-net2220-backup-4321 -Folder C:\CourseLab\ -KeyPrefix windows -Recurse
PS C:\Users\Administrator>
```

### Step 3 - List the bucket from Linux to verify the copy happened.
We've run the "proof" line first and then the command`aws s3 ls s3://graybeal-net2220-backup-4321 --recursive`to get the contents of our bucket, recursively.
```
[ec2-user@ip-172-31-31-229 ~]$ id; hostname; date; aws s3 ls s3://graybeal-net2220-backup-4321 --recursive
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
ip-172-31-31-229.ec2.internal
Fri Dec  4 23:16:04 UTC 2026
2026-11-30 17:26:08         12 linux/published/notice.txt
2026-11-30 17:26:08          6 linux/working/draft.txt
2026-11-30 17:29:26         13 windows/Published/notice.txt
[ec2-user@ip-172-31-31-229 ~]$ 
```

# Part 5 - Backup your on-premises virtual machine

### Step 1 - Check for AWS CLI: `aws --version`
```
andy@splunker:~$ aws --version
aws-cli/2.31.35 Python/3.14.4 Linux/7.0.0-44-generic source/x86_64.ubuntu.26
andy@splunker:~$ 
```

### Step 2 - Get AWS Credentials 
No Screenshots.

### Step 3 - Put those credentials in `~/.aws` and then configure AWS CLI to the `us-east-1` region
```
andy@splunker:~$ mkdir ~/.aws
andy@splunker:~$ vim ~/.aws/credentials
andy@splunker:~$ aws configure
AWS Access Key ID [****************BRDO]: 
AWS Secret Access Key [****************PzCb]: 
AWS Session Token [****************0IzL]: 
Default region name [None]: us-east-1
Default output format [None]: 
andy@splunker:~$ 
```

### Step 4 - Create test data and it's hash
```
andy@splunker:~$ mkdir -p ~/onprem-data ; echo "on-premises record" > ~/onprem-data/record.txt ; sha256sum ~/onprem-data/record.txt
be05c332038135b0fbbd4546dacf0a08298f54bb518335530cd3d88654a52958  /home/andy/onprem-data/record.txt
```
Our hash for `record.txt`is: `be05c332038135b0fbbd4546dacf0a08298f54bb518335530cd3d88654a52958`

### Step 5 - Back it up to the S3 bucket
```
andy@splunker:~$ aws s3 cp ~/onprem-data s3://graybeal-net2220-backup-4321/onprem/ --recursive
upload: onprem-data/record.txt to s3://graybeal-net2220-backup-4321/onprem/record.txt
andy@splunker:~$ 
```

### Step 6 - Delete Credentials and List Bucket Contents
A. Delete credentials on Linux VM
```
andy@splunker:~$ rm ~/.aws/credentials 
andy@splunker:~$ 
```

B. On EC2 Linux server list the contents of your bucket.
```
[ec2-user@ip-172-31-31-229 ~]$ aws s3 ls s3://graybeal-net2220-backup-4321 --recursive
2026-11-30 17:26:08         12 linux/published/notice.txt
2026-11-30 17:26:08          6 linux/working/draft.txt
2026-12-05 01:26:32         19 onprem/record.txt
2026-11-30 17:29:26         13 windows/Published/notice.txt
[ec2-user@ip-172-31-31-229 ~]$ 
```
As expected we have the correct folders: `linux`, `onprem` and `windows`.

# Part 6 - Data Restoration and Checksums
### Step 1 - Restore Linux Data and Checksum

A. Linux copy from s3 to /srv/restore-test
```
[ec2-user@ip-172-31-31-229 ~]$ sudo aws s3 cp s3://graybeal-net2220-backup-4321/linux /srv/restore-test --recursive
download: s3://graybeal-net2220-backup-4321/linux/working/draft.txt to ../../srv/restore-test/working/draft.txt
download: s3://graybeal-net2220-backup-4321/linux/published/notice.txt to ../../srv/restore-test/published/notice.txt
```

B. Proof line
```
[ec2-user@ip-172-31-31-229 ~]$ id; hostname; date
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
ip-172-31-31-229.ec2.internal
Sat Dec  5 02:01:42 UTC 2026
```

C. Checksums
```
[ec2-user@ip-172-31-31-229 ~]$ sudo sha256sum /srv/courselab/published/notice.txt /srv/restore-test/published/notice.txt
3a089a12970c0260d95eaf6e7c246e3ddc3721c767ea5aadc64a21cf13e2be6c  /srv/courselab/published/notice.txt
3a089a12970c0260d95eaf6e7c246e3ddc3721c767ea5aadc64a21cf13e2be6c  /srv/restore-test/published/notice.txt
[ec2-user@ip-172-31-31-229 ~]$ 
```
Checksums check out.
### Step 2 - Restore Windows data and Checksum

A. Windows copy from s3 to C:\RestoreTest
```
PS C:\Users\Administrator> Read-S3Object -BucketName graybeal-net2220-backup-4321 -KeyPrefix windows -Folder C:\RestoreTest                                                                           
Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         12/5/2026   2:17 AM                RestoreTest
```

B. Proof Line
```
PS C:\Users\Administrator> whoami; hostname; Get-Date
ec2amaz-toecnjs\administrator
EC2AMAZ-TOECNJS

Saturday, December 5, 2026 2:17:52 AM
```

C. Checksums
```
PS C:\Users\Administrator> Get-FileHash C:\CourseLab\Published\notice.txt, C:\RestoreTest\Published\notice.txt

Algorithm       Hash                                                                   Path
---------       ----                                                                   ----
SHA256          5FF3DA52B2A99F0EBBB5A4AF0421B7C2FE4A19C29869CB168A0C1B8A1F2201F0       C:\Cours...
SHA256          5FF3DA52B2A99F0EBBB5A4AF0421B7C2FE4A19C29869CB168A0C1B8A1F2201F0       C:\Resto...
```

### Step 3 - Restore On-prem data and Checksum
A. Copy file from S3 to EC2 /srv/restore-onprem
```
[ec2-user@ip-172-31-31-229 ~]$ sudo aws s3 cp s3://graybeal-net2220-backup-4321/onprem/ /srv/restore-onprem --recursive
download: s3://graybeal-net2220-backup-4321/onprem/record.txt to ../../srv/restore-onprem/record.txt
```

B. Checksum
```
[ec2-user@ip-172-31-31-229 ~]$ sudo sha256sum /srv/restore-onprem/record.txt 
be05c332038135b0fbbd4546dacf0a08298f54bb518335530cd3d88654a52958  /srv/restore-onprem/record.txt
[ec2-user@ip-172-31-31-229 ~]$ 
```
Compare to:  `be05c332038135b0fbbd4546dacf0a08298f54bb518335530cd3d88654a52958`
And the checksum passes.

# Part 7 - Record one failed restore or access problem
### Step 1 - No real problems 
No issues arose, other than mistyping commands and that was easy to fix.

### Step 2 - Use fictional problem
We forgot to type `sudo` before our command that needed `sudo` to run.

### Step 3 - Copy the files from S3 to `/srv/restore-fail` on EC2, without using `sudo`
#### A. Record the Error
```
[ec2-user@ip-172-31-31-229 restore-fail]$ aws s3 cp s3://graybeal-net2220-backup-4321/linux/ /srv/restore-fail --recursive
download failed: s3://graybeal-net2220-backup-4321/linux/published/notice.txt to published/notice.txt Could not create directory /srv/restore-fail/published: [Errno 13] Permission denied: '/srv/restore-fail/published'
download failed: s3://graybeal-net2220-backup-4321/linux/working/draft.txt to working/draft.txt Could not create directory /srv/restore-fail/working: [Errno 13] Permission denied: '/srv/restore-fail/working'
```

#### B. The Cause
Running this particular command without `sudo` causes a permissions issue which is shown by the command responses here: `"Could not create directory"` and `"Permission denied"`. The `ec2-user` doesn't have the privileges needed to run this command.  We need the command to have the privileges that `sudo` grants us for the command to work properly.

`sudo` lets us run a command as another user if we are authorized to do so. By default this user is `root` and runs the command with `root` privileges.  I first learned "super-user do" as a mnemonic, but 'substitute user, do' better describes how it can run a command as another user in general.  To use `sudo`, our user or our group must match a rule in the sudoers configuration, usually in `/etc/sudoers` or a file under `/etc/sudoers.d/`.

This is out of scope for this example, but is handy to know: `sudo` as we are using it only gives privileges to that command, not the whole shell.  `sudo -i` starts a root shell while `sudo -iu username` starts a shell for that user.  This particular usage should be wielded lightly though.

`sudo` is way more complex than this and can be referenced in the manual page, `man sudo`.

#### C. The Fix
Add `sudo` in front of the command.

#### D. The test
Here we run the command again, this time with the `sudo` command before the rest of the command.
```
[ec2-user@ip-172-31-31-229 restore-fail]$ sudo aws s3 cp s3://graybeal-net2220-backup-4321/linux/ /srv/restore-fail --recursive
download: s3://graybeal-net2220-backup-4321/linux/working/draft.txt to working/draft.txt
download: s3://graybeal-net2220-backup-4321/linux/published/notice.txt to published/notice.txt
[ec2-user@ip-172-31-31-229 restore-fail]$ 
```

Next to double check we recursively list the contents of `/srv/restore-fail/`
```
[ec2-user@ip-172-31-31-229 ~]$ ls -alR /srv/restore-fail 
/srv/restore-fail:
total 0
drwxr-xr-x. 4 root root 38 Dec  5 19:11 .
drwxr-xr-x. 7 root root 97 Dec  5 19:09 ..
drwxr-xr-x. 2 root root 24 Dec  5 19:11 published
drwxr-xr-x. 2 root root 23 Dec  5 19:11 working

/srv/restore-fail/published:
total 4
drwxr-xr-x. 2 root root 24 Dec  5 19:11 .
drwxr-xr-x. 4 root root 38 Dec  5 19:11 ..
-rw-r--r--. 1 root root 12 Nov 30 17:26 notice.txt

/srv/restore-fail/working:
total 4
drwxr-xr-x. 2 root root 23 Dec  5 19:11 .
drwxr-xr-x. 4 root root 38 Dec  5 19:11 ..
-rw-r--r--. 1 root root  6 Nov 30 17:26 draft.txt
[ec2-user@ip-172-31-31-229 ~]$ 
```
Alright, we see those files have been copied into their respective directories.  Using `sudo` in front of that command worked.

# Part 8 - Diagnose a fault on each platform from the logs

## Linux Scenario 1 - The web service will not start

#### A. Symptom: Website is down; Verify that the website is down: `curl`
```
[ec2-user@ip-172-31-31-229 ~]$ curl localhost
curl: (7) Failed to connect to localhost:80 after 0 ms: Could not connect to server
[ec2-user@ip-172-31-31-229 ~]$ 
```

#### B.a Status Check: `sudo systemctl status nginx`
```
[ec2-user@ip-172-31-31-229 ~]$ sudo systemctl status nginx
× nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
     Active: failed (Result: exit-code) since Sun 2026-12-06 01:26:50 UTC; 4s ago
   Duration: 1min 36.824s
    Process: 5809 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 5810 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=1/FAILURE)
        CPU: 18ms

Dec 06 01:26:50 ip-172-31-31-229.ec2.internal systemd[1]: Starting nginx.service - The nginx HTTP and reverse proxy server...
Dec 06 01:26:50 ip-172-31-31-229.ec2.internal nginx[5810]: nginx: [emerg] unknown directive "server_nam" in /etc/nginx/nginx.conf:40
Dec 06 01:26:50 ip-172-31-31-229.ec2.internal nginx[5810]: nginx: configuration file /etc/nginx/nginx.conf test failed
Dec 06 01:26:50 ip-172-31-31-229.ec2.internal systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
Dec 06 01:26:50 ip-172-31-31-229.ec2.internal systemd[1]: nginx.service: Failed with result 'exit-code'.
Dec 06 01:26:50 ip-172-31-31-229.ec2.internal systemd[1]: Failed to start nginx.service - The nginx HTTP and reverse proxy server.
[ec2-user@ip-172-31-31-229 ~]$ 
```

#### B.b Log evidence: `journalctl -u nginx` 
 ```
Dec 06 01:05:14 ip-172-31-31-229.ec2.internal systemd[1]: Starting nginx.service - The nginx HTTP and reverse proxy server...
Dec 06 01:05:14 ip-172-31-31-229.ec2.internal nginx[5004]: nginx: [emerg] unknown directive "server_nam" in /etc/nginx/nginx.conf:40
Dec 06 01:05:14 ip-172-31-31-229.ec2.internal nginx[5004]: nginx: configuration file /etc/nginx/nginx.conf test failed
Dec 06 01:05:14 ip-172-31-31-229.ec2.internal systemd[1]: nginx.service: Control process exited, code=exited, status=1/FAILURE
Dec 06 01:05:14 ip-172-31-31-229.ec2.internal systemd[1]: nginx.service: Failed with result 'exit-code'.
Dec 06 01:05:14 ip-172-31-31-229.ec2.internal systemd[1]: Failed to start nginx.service - The nginx HTTP and reverse proxy server.
 ```

#### B.c Config file test: `sudo nginx -t`
```
[ec2-user@ip-172-31-31-229 ~]$ sudo nginx -t
nginx: [emerg] unknown directive "server_nam" in /etc/nginx/nginx.conf:40
nginx: configuration file /etc/nginx/nginx.conf test failed
[ec2-user@ip-172-31-31-229 ~]$ 
```

#### C. Cause
If you look at the output from the config file test it tells you the issue.  A translation could be: "`server_nam` is not a valid directive in file `/etc/nginx/nginx.conf` on line 40."

We can easily deduce that directive name is actually `server_name`.  To make sure though we could look up the directives for nginx in a man page.  But it was easy to verify this without a reference because in the nginx config file there were settings for both the cleartext server and a TLS server and they are basically the same, excepting for the certificate configuration in TLS section of the config file of course.

#### D.a Fix: Edit `/etc/nginx/nginx.conf`
Edit `/etc/nginx/nginx.conf` and replace `server_nam` with `server_name`.
If you enjoy `vim` and regex:
```
sudo vim /etc/nginx.conf
:%s/\<server_nam\>/server_name/g
:wq
```
If you hate regex just type: `/server_nam` and it will search for that and you can manually replace the search result instance that is wrong.

#### D.b Fix: Test configuration file:  `sudo nginx -t`
```
[ec2-user@ip-172-31-31-229 ~]$ sudo nginx -t
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
[ec2-user@ip-172-31-31-229 ~]$ 
```
From this we can see that the configuration file test passed.

#### D.c Status check: `sudo systemctl status ngnix`
```
[ec2-user@ip-172-31-31-229 ~]$ sudo systemctl status nginx
● nginx.service - The nginx HTTP and reverse proxy server
     Loaded: loaded (/usr/lib/systemd/system/nginx.service; enabled; preset: disabled)
     Active: active (running) since Sun 2026-12-06 01:25:13 UTC; 32s ago
    Process: 5649 ExecStartPre=/usr/bin/rm -f /run/nginx.pid (code=exited, status=0/SUCCESS)
    Process: 5652 ExecStartPre=/usr/sbin/nginx -t (code=exited, status=0/SUCCESS)
    Process: 5666 ExecStart=/usr/sbin/nginx (code=exited, status=0/SUCCESS)
   Main PID: 5686 (nginx)
      Tasks: 3 (limit: 1059)
     Memory: 3.4M
        CPU: 76ms
     CGroup: /system.slice/nginx.service
             ├─5686 "nginx: master process /usr/sbin/nginx"
             ├─5687 "nginx: worker process"
             └─5688 "nginx: worker process"

Dec 06 01:25:13 ip-172-31-31-229.ec2.internal systemd[1]: Starting nginx.service - The nginx HTTP and reverse proxy server...
Dec 06 01:25:13 ip-172-31-31-229.ec2.internal nginx[5652]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Dec 06 01:25:13 ip-172-31-31-229.ec2.internal nginx[5652]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Dec 06 01:25:13 ip-172-31-31-229.ec2.internal systemd[1]: Started nginx.service - The nginx HTTP and reverse proxy server.
[ec2-user@ip-172-31-31-229 ~]$ 
```
System status is looking good.

#### D.d Fix: Output from logfile
```
Dec 06 00:39:51 ip-172-31-31-229.ec2.internal systemd[1]: Starting nginx.service - The nginx HTTP and reverse proxy server...
Dec 06 00:39:51 ip-172-31-31-229.ec2.internal nginx[4122]: nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
Dec 06 00:39:51 ip-172-31-31-229.ec2.internal nginx[4122]: nginx: configuration file /etc/nginx/nginx.conf test is successful
Dec 06 00:39:51 ip-172-31-31-229.ec2.internal systemd[1]: Started nginx.service - The nginx HTTP and reverse proxy server.
```
From this we can see that the `nginx` service started without issue.

#### E.a Test on localhost: `curl localhost`
```
[ec2-user@ip-172-31-31-229 ~]$ curl http://localhost
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>

	<h1>graybeal-linux: TEAM SERVICE PAGE</h1>


	<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
[ec2-user@ip-172-31-31-229 ~]$ 
```
Curl successfully accesses our website locally.

#### E.b Test from outside AWS: `curl 54.196.144.187`
```
andy@splunker:~$ curl 54.196.144.187
<!DOCTYPE html>
<html>
<head>
<title>Welcome to nginx!</title>
<style>
html { color-scheme: light dark; }
body { width: 35em; margin: 0 auto;
font-family: Tahoma, Verdana, Arial, sans-serif; }
</style>
</head>
<body>

	<h1>graybeal-linux: TEAM SERVICE PAGE</h1>


	<h1>Welcome to nginx!</h1>
<p>If you see this page, nginx is successfully installed and working.
Further configuration is required for the web server, reverse proxy, 
API gateway, load balancer, content cache, or other features.</p>

<p>For online documentation and support please refer to
<a href="https://nginx.org/">nginx.org</a>.<br/>
To engage with the community please visit
<a href="https://community.nginx.org/">community.nginx.org</a>.<br/>
For enterprise grade support, professional services, additional 
security features and capabilities please refer to
<a href="https://f5.com/nginx">f5.com/nginx</a>.</p>

<p><em>Thank you for using nginx.</em></p>
</body>
</html>
andy@splunker:~$ 
```
`curl` accesses our web server and successfully displays a webpage from outside of the AWS network; from one of my own computers here at my home.
#### F. `id; hostname; date`
```
[ec2-user@ip-172-31-31-229 ~]$ id; hostname; date
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
ip-172-31-31-229.ec2.internal
Sun Dec  6 00:42:20 UTC 2026
[ec2-user@ip-172-31-31-229 ~]$ 
```


## Windows Scenario 1 - Web page unavailable after restart

Excerpt from Simulated Troubleshooting Logs:
>## Windows 1 The web page is unavailable after a restart
_Simulated System log excerpts from Service Control Manager_
**TimeCreated : 11/30/2026 10:00:12 AM**
**ProviderName: Service Control Manager**
**Id         : 7040**
**Message    : The start type of the World Wide Web Publishing Service service was**
   **changed from auto start to disabled.**
**TimeCreated : 11/30/2026 10:08:44 AM**
**ProviderName: Service Control Manager**
**Id         : 7000**
**Message    : The World Wide Web Publishing Service service failed to start due to**
    **the following error:**
             **The service cannot be started, either because it is disabled or**
   **because it has no enabled devices associated with it.**



#### A. Symptom - Website does not load; Verify website is not accessible
```
PS C:\Users\Administrator> curl localhost
curl : Unable to connect to the remote server
At line:1 char:1
+ curl localhost
+ ~~~~~~~~~~~~~~
    + CategoryInfo          : InvalidOperation: (System.Net.HttpWebRequest:HttpWebRequest) [Invoke-WebRequest], WebException
    + FullyQualifiedErrorId : WebCmdletWebResponseException,Microsoft.PowerShell.Commands.InvokeWebRequestCommand

PS C:\Users\Administrator>
```
From this we have verified the website is down.

#### B.a. Status Check: `Get-Service W3SVC`
```
PS C:\Users\Administrator> Get-Service W3SVC | Select-Object Status, StartType

 Status StartType
 ------ ---------
Stopped  Disabled


PS C:\Users\Administrator>
```
We check the status of the service, and it's been disabled!  Grrr.

#### B.b. Log Evidence: 
```
PS C:\Users\Administrator> Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Service Control Manager'; Id=7036} |
>>     Where-Object { $_.Message -match 'World Wide Web Publishing Service|W3SVC' } |
>>     Select-Object -First 10 TimeCreated, Id, Message

TimeCreated             Id Message
-----------             -- -------
12/6/2026 1:50:49 PM  7036 The World Wide Web Publishing Service service entered the stopped state.
12/6/2026 1:38:45 PM  7036 The W3SVC service entered the running state.
12/6/2026 3:49:42 AM  7036 The World Wide Web Publishing Service service entered the stopped state.
12/5/2026 11:49:33 PM 7036 The W3SVC service entered the running state.
12/5/2026 10:43:28 PM 7036 The World Wide Web Publishing Service service entered the stopped state.
12/5/2026 6:43:17 PM  7036 The W3SVC service entered the running state.
12/5/2026 3:11:38 AM  7036 The World Wide Web Publishing Service service entered the stopped state.
12/4/2026 11:11:27 PM 7036 The W3SVC service entered the running state.
11/30/2026 6:09:37 PM 7036 The World Wide Web Publishing Service service entered the stopped state.
11/30/2026 4:53:38 PM 7036 The W3SVC service entered the running state.


PS C:\Users\Administrator>
```
We see here in the log that the W3SVC has entered a "stopped state" time stamped "12/6/2026 1:50:49 PM"

#### C. Cause
The service has been disabled.

#### D. Fix
Re-enable the service and hope that nothing more sinister is at play.
```
PS C:\Users\Administrator> Set-Service W3SVC -StartupType Automatic ; Start-Service W3SVC
PS C:\Users\Administrator>
```
We started the service, and didn't receive any complaints so far.  Let's have a quick look at the logs.

```
PS C:\Users\Administrator> Get-WinEvent -FilterHashtable @{LogName='System'; ProviderName='Service Control Manager'; Id=7036} |
>>     Where-Object { $_.Message -match 'World Wide Web Publishing Service|W3SVC' } |
>>     Select-Object -First 10 -Property TimeCreated, Id, Message

TimeCreated             Id Message
-----------             -- -------
12/7/2026 2:26:11 PM  7036 The W3SVC service entered the running state.
12/7/2026 2:29:53 AM  7036 The World Wide Web Publishing Service service entered the stopped state.
12/6/2026 10:56:31 PM 7036 The World Wide Web Publishing Service service entered the running state.
12/6/2026 10:55:03 PM 7036 The World Wide Web Publishing Service service entered the stopped state.
12/6/2026 10:29:42 PM 7036 The W3SVC service entered the running state.
12/6/2026 9:40:27 PM  7036 The World Wide Web Publishing Service service entered the stopped state.
12/6/2026 5:40:13 PM  7036 The W3SVC service entered the running state.
12/6/2026 5:38:58 PM  7036 The World Wide Web Publishing Service service entered the stopped state.
12/6/2026 4:21:16 PM  7036 The World Wide Web Publishing Service service entered the running state.
12/6/2026 1:50:49 PM  7036 The World Wide Web Publishing Service service entered the stopped state.


PS C:\Users\Administrator>
```
Here we see the service has been started.
#### E.a Retest - Try the website locally
```
PS C:\Users\Administrator> Invoke-WebRequest http://localhost -UseBasicParsing


StatusCode        : 200
StatusDescription : OK
Content           : <h1>graybeal-windows: TEAM SERVICE PAGE</h1>
RawContent        : HTTP/1.1 200 OK
                    Accept-Ranges: bytes
                    Content-Length: 44
                    Content-Type: text/html
                    Date: Sun, 06 Dec 2026 16:22:07 GMT
                    ETag: "392f9ce4f275dd1:0"
                    Last-Modified: Mon, 16 Nov 2026 17:49:56 GMT
                    Server...
Forms             :
Headers           : {[Accept-Ranges, bytes], [Content-Length, 44], [Content-Type, text/html], [Date, Sun, 06 Dec 2026 16:22:07
                    GMT]...}
Images            : {}
InputFields       : {}
Links             : {}
ParsedHtml        :
RawContentLength  : 44



PS C:\Users\Administrator>
```

#### E.b Retest - Try the website from my computer
```
andy@splunker:~$ curl 52.90.54.35
<h1>graybeal-windows: TEAM SERVICE PAGE</h1>andy@splunker:~$
```
Alright, our website is back up.


#### FAILED SIGN-INS and EVENT 4625
```
PS C:\Users\Administrator> Get-WinEvent -FilterHashtable @{LogName='Security';Id=4625} -MaxEvents 5


   ProviderName: Microsoft-Windows-Security-Auditing

TimeCreated                      Id LevelDisplayName Message
-----------                      -- ---------------- -------
11/16/2026 6:02:48 PM          4625 Information      An account failed to log on....
11/16/2026 6:01:48 PM          4625 Information      An account failed to log on....
11/15/2026 5:54:14 AM          4625 Information      An account failed to log on....
11/15/2026 5:53:50 AM          4625 Information      An account failed to log on....
11/15/2026 5:53:49 AM          4625 Information      An account failed to log on....


PS C:\Users\Administrator>
```
Event ID 4625 is an account failed to logon.  Here is [Microsoft's reference page](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625) for Event ID 4625.

# Part 9 - Read server metrics in Cloudwatch

`CPU Utilization (%):`
``` 
 12.70 ┤    ╭─╮
 11.45 ┤    │ │
 10.20 ┤   ╭╯ ╰╮
  8.96 ┤   │   │
  7.71 ┤  ╭╯   ╰╮
  6.46 ┤  │     │                           ╭─╮
  5.21 ┤ ╭╯     ╰╮                         ╭╯ ╰╮
  3.97 ┤ │       │                        ╭╯   ╰╮
  2.72 ┤╭╯       ╰╮                      ╭╯     ╰╮
  1.47 ┤│         │                     ╭╯       ╰╮
  0.22 ┼╯         ╰─────────────────────╯         ╰────────────────
         graybeal-linux  — CPU last hour — 2026-12-06 17:32 UTC
```

`Network in (bytes):`
```
 210.14 ┤    ╭╮
 189.12 ┤    │╰╮
 168.11 ┤   ╭╯ │
 147.10 ┤   │  ╰╮
 126.09 ┤  ╭╯   │
 105.07 ┤  │    ╰╮                           ╭─╮
  84.06 ┤ ╭╯     │                          ╭╯ ╰╮
  63.05 ┤ │      ╰╮                        ╭╯   ╰╮
  42.03 ┤╭╯       │                       ╭╯     ╰╮
  21.02 ┤│        ╰╮                     ╭╯       ╰╮
   0.01 ┼╯         ╰─────────────────────╯         ╰────────────────
         graybeal-linux — Network In (MiB per 5 min), last hour — 2026-12-06 17:32 UTC
```

The first peak is a operating system update and the second peak is an application installation.


# Part 10 - Build and test backup scripts (AI Applied Section)
A. Task
To get AI to extend  the prior scripts that run a "health check" to be able to  backup up the courselab data with an exit code showing a 0 or 1, a pass or fail respectfully.

B. Prompt summary
Extend the original scripts to include backing up course data to an s3 bucket with a timestamped destination and an exit code showing pass or fail on any of the checks.

C. What was run
### Linux 
#### Script run output and exit code check:

Here I run the script, and then assign the exit code `$?` to a variable `$status` and then use `printf` to output that status. And then at the end is the "Proof line"
```
[ec2-user@ip-172-31-31-229 ~]$ sudo ./m3_backup_and_check.sh 
=== Service status ===
nginx: running
sshd: running
=== Free space ===
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  2.4G  5.6G  31% /
/dev/nvme1n1    960M   40M  921M   5% /srv/data
=== Listening TCP ports (informational) ===
State      Recv-Q     Send-Q         Local Address:Port           Peer Address:Port     
LISTEN     0          511                  0.0.0.0:80                  0.0.0.0:*        
LISTEN     0          128                  0.0.0.0:22                  0.0.0.0:*        
LISTEN     0          511                     [::]:80                     [::]:*        
LISTEN     0          128                     [::]:22                     [::]:*        
=== S3 backup ===
Destination: s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-23-24-5503/
upload: ../../srv/courselab/published/notice.txt.bak to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-23-24-5503/published/notice.txt.bak
upload: ../../srv/courselab/published/notice.txt to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-23-24-5503/published/notice.txt
upload: ../../srv/courselab/working/draft.txt to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-23-24-5503/working/draft.txt
PASS: backup uploaded; nginx running; required disks have sufficient free space
[ec2-user@ip-172-31-31-229 ~]$ status=$?
[ec2-user@ip-172-31-31-229 ~]$ printf 'Script exit code: %s\n' "$status"
Script exit code: 0
[ec2-user@ip-172-31-31-229 ~]$ id; hostname; date
uid=1000(ec2-user) gid=1000(ec2-user) groups=1000(ec2-user),4(adm),10(wheel),190(systemd-journal) context=unconfined_u:unconfined_r:unconfined_t:s0-s0:c0.c1023
ip-172-31-31-229.ec2.internal
Sun Dec  6 19:23:54 UTC 2026
[ec2-user@ip-172-31-31-229 ~]$ 
```

#### Listing of bucket:
```
[ec2-user@ip-172-31-31-229 ~]$ sudo aws s3 ls "s3://graybeal-net2220-backup-4321/course-backups/linux" --recursive
2026-12-06 19:19:23         12 course-backups/linux/2026-12-06T19-19-22-5338/published/notice.txt
2026-12-06 19:19:23         12 course-backups/linux/2026-12-06T19-19-22-5338/published/notice.txt.bak
2026-12-06 19:19:23          6 course-backups/linux/2026-12-06T19-19-22-5338/working/draft.txt
```
Here we see that after the "PASS test", it has copied files to the timestamped destination on the S3 bucket.
#### Failure test
```
[ec2-user@ip-172-31-31-229 ~]$ sudo systemctl stop nginx
[ec2-user@ip-172-31-31-229 ~]$ sudo ./m3_backup_and_check.sh 
=== Service status ===
nginx: not running
FAIL check: nginx is not running
sshd: running
=== Free space ===
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  2.4G  5.6G  31% /
/dev/nvme1n1    960M   40M  921M   5% /srv/data
=== Listening TCP ports (informational) ===
State       Recv-Q      Send-Q           Local Address:Port           Peer Address:Port      
LISTEN      0           128                    0.0.0.0:22                  0.0.0.0:*         
LISTEN      0           128                       [::]:22                     [::]:*         
=== S3 backup ===
Destination: s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-35-13-6004/
upload: ../../srv/courselab/published/notice.txt.bak to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-35-13-6004/published/notice.txt.bak
upload: ../../srv/courselab/published/notice.txt to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-35-13-6004/published/notice.txt
upload: ../../srv/courselab/working/draft.txt to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T19-35-13-6004/working/draft.txt
FAIL: nginx is not running
[ec2-user@ip-172-31-31-229 ~]$ status=$?
[ec2-user@ip-172-31-31-229 ~]$ printf 'Script exit code %s\n' "$status"
Script exit code 1
[ec2-user@ip-172-31-31-229 ~]$ 
[ec2-user@ip-172-31-31-229 ~]$ sudo systemctl start nginx
[ec2-user@ip-172-31-31-229 ~]$ 
```
Here we see the script alerting us to the failed web server.

#### Validation
```
[ec2-user@ip-172-31-31-229 ~]$ sudo ./m3_backup_and_check.sh 
=== Service status ===
nginx: running
sshd: running
=== Free space ===
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  8.0G  2.4G  5.6G  31% /
/dev/nvme1n1    960M   40M  921M   5% /srv/data
=== Listening TCP ports (informational) ===
State          Recv-Q          Send-Q                   Local Address:Port                   Peer Address:Port         
LISTEN         0               511                            0.0.0.0:80                          0.0.0.0:*            
LISTEN         0               128                            0.0.0.0:22                          0.0.0.0:*            
LISTEN         0               511                               [::]:80                             [::]:*            
LISTEN         0               128                               [::]:22                             [::]:*            
=== S3 backup ===
Destination: s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T20-31-34-7958/
upload: ../../srv/courselab/published/notice.txt.bak to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T20-31-34-7958/published/notice.txt.bak
upload: ../../srv/courselab/working/draft.txt to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T20-31-34-7958/working/draft.txt
upload: ../../srv/courselab/published/notice.txt to s3://graybeal-net2220-backup-4321/course-backups/linux/2026-12-06T20-31-34-7958/published/notice.txt
PASS: backup uploaded; nginx running; required disks have sufficient free space
[ec2-user@ip-172-31-31-229 ~]$ status=$?
[ec2-user@ip-172-31-31-229 ~]$ printf 'Script exit code %s\n' "$status"
Script exit code 0
[ec2-user@ip-172-31-31-229 ~]$ 
```
Here we ran the script one more time after we re-enabled the web server.  Everything worked fine, notice the exit code 0.

### Backup and check script code
#### m3_backup_and_check.sh
```
#!/usr/bin/env bash
# Amazon Linux 2023; run with sudo. Set BUCKET before use.
BUCKET='graybeal-net2220-backup-4321'
SOURCE='/srv/courselab'
MIN_FREE_PERCENT=10
failures=()

fail() { failures+=("$1"); printf 'FAIL check: %s\n' "$1"; }

echo '=== Service status ==='
for service in nginx sshd; do
    if systemctl is-active --quiet "$service"; then
        printf '%s: running\n' "$service"
    else
        printf '%s: not running\n' "$service"
        [[ $service == nginx ]] && fail 'nginx is not running'
    fi
done

echo '=== Free space ==='
if df -h / /srv/data; then :; else fail 'disk report failed'; fi
for path in / /srv/data; do
    if ! mount=$(findmnt -n -o TARGET --target "$path" 2>/dev/null); then
        fail "cannot check filesystem for $path"
        continue
    fi
    if [[ $path == /srv/data && $mount != /srv/data ]]; then
        fail '/srv/data is not mounted'
        continue
    fi
    if ! percent=$(df -P "$path" 2>/dev/null | awk 'NR==2 {gsub(/%/, "", $5); print 100-$5}'); then
        fail "cannot check free space for $path"
    elif [[ ! $percent =~ ^[0-9]+$ ]]; then
        fail "cannot read free space for $path"
    elif (( percent < MIN_FREE_PERCENT )); then
        fail "$path has only $percent% free (minimum $MIN_FREE_PERCENT%)"
    fi
done

echo '=== Listening TCP ports (informational) ==='
ss -ltn || echo 'Port report unavailable'

echo '=== S3 backup ==='
if [[ $BUCKET == REPLACE_WITH_BUCKET_NAME || -z $BUCKET ]]; then
    fail 'S3 bucket name has not been set'
elif ! command -v aws >/dev/null 2>&1; then
    fail 'AWS CLI is unavailable'
elif [[ ! -d $SOURCE ]]; then
    fail "source directory $SOURCE is missing"
elif find "$SOURCE" -type l -print -quit | grep -q .; then
    fail 'source contains a symbolic link; review its target before backing up'
elif ! find "$SOURCE" -type f -print -quit | grep -q .; then
    fail 'source directory contains no regular files'
elif find "$SOURCE" -type f ! -readable -print -quit | grep -q .; then
    fail 'one or more source files cannot be read'
else
    # A unique prefix keeps this run separate from earlier backups.
    destination="s3://$BUCKET/course-backups/linux/$(date -u +%Y-%m-%dT%H-%M-%S)-$$/"
    printf 'Destination: %s\n' "$destination"

    if ! aws s3 cp "$SOURCE/" "$destination" --recursive --no-follow-symlinks; then
        fail 'S3 upload failed'
    elif ! listing=$(aws s3 ls "$destination" --recursive); then
        fail 'could not list S3 backup for verification'
    elif [[ -z $listing ]]; then
        fail 'S3 backup contains no objects'
    fi
fi

if (( ${#failures[@]} )); then
    printf 'FAIL: %s\n' "${failures[*]}"
    exit 1
fi
echo 'PASS: backup uploaded; nginx running; required disks have sufficient free space'
exit 0
```


### Windows
#### Script output

```
PS C:\Users\Administrator> .\m3_backup_and_check.ps1
=== Service status ===
W3SVC: Running
LanmanServer: Running

=== Free space on each volume ===

DriveLetter FileSystemLabel FileSystem SizeGB FreeGB
----------- --------------- ---------- ------ ------
          C                 NTFS           30  11.55
          D Data            NTFS         0.98   0.97



=== Listening TCP ports (informational) ===

LocalAddress LocalPort
------------ ---------
::                  80
::                 135
0.0.0.0            135
172.31.28.61       139
::                 445
::                3389
0.0.0.0           3389
::                5985
::               47001
::               49664
0.0.0.0          49664
::               49665
0.0.0.0          49665
::               49666
0.0.0.0          49666
::               49667
0.0.0.0          49667
::               49668
0.0.0.0          49668
::               49669
0.0.0.0          49669
::               49670
0.0.0.0          49670



=== S3 backup ===
Destination: s3://graybeal-net2220-backup-4321/course-backups/windows/2026-12-06T22-44-08-e53d4e0a9a2f43a8a7afab665ca18b52/
upload: ..\..\courselab\Published\notice.txt to s3://graybeal-net2220-backup-4321/course-backups/windows/2026-12-06T22-44-08-e53d4e0a9a2f43a8a7afab665ca18b52/Published/notice.txt
PASS: backup uploaded; W3SVC running; required volumes have sufficient free space
PS C:\Users\Administrator> $LASTEXITCODE
0
PS C:\Users\Administrator>
```
This shows us that the script works and has an exit code of 0.

#### Listing of what is in the S3 bucket
```
PS C:\Users\Administrator> aws s3 ls "s3://graybeal-net2220-backup-4321/course-backups/windows/" --recursive
2026-12-06 22:44:10         13 course-backups/windows/2026-12-06T22-44-08-e53d4e0a9a2f43a8a7afab665ca18b52/Published/notice.txt
PS C:\Users\Administrator>
```
This shows us that it copied over the data into a time-stamped unique folder.


#### Failure test
```
PS C:\Users\Administrator> Stop-Service W3SVC
PS C:\Users\Administrator> .\m3_backup_and_check.ps1
=== Service status ===
W3SVC: Stopped
FAIL check: W3SVC is not running
LanmanServer: Running

=== Free space on each volume ===

DriveLetter FileSystemLabel FileSystem SizeGB FreeGB
----------- --------------- ---------- ------ ------
          C                 NTFS           30  11.55
          D Data            NTFS         0.98   0.97



=== Listening TCP ports (informational) ===

LocalAddress LocalPort
------------ ---------
::                 135
0.0.0.0            135
172.31.28.61       139
::                 445
::                3389
0.0.0.0           3389
::                5985
::               47001
::               49664
0.0.0.0          49664
::               49665
0.0.0.0          49665
::               49666
0.0.0.0          49666
::               49667
0.0.0.0          49667
::               49668
0.0.0.0          49668
::               49669
0.0.0.0          49669
::               49670
0.0.0.0          49670



=== S3 backup ===
Destination: s3://graybeal-net2220-backup-4321/course-backups/windows/2026-12-06T22-55-14-5f91f7f2d1814bdcbfacddb48e74df68/
upload: ..\..\courselab\Published\notice.txt to s3://graybeal-net2220-backup-4321/course-backups/windows/2026-12-06T22-55-14-5f91f7f2d1814bdcbfacddb48e74df68/Published/notice.txt
FAIL: W3SVC is not running
PS C:\Users\Administrator> $LASTEXITCODE
1
PS C:\Users\Administrator>
```
I've stopped the W3SVC service, and the script recognized it and left us an exit code of 1.

#### Validation
```
PS C:\Users\Administrator> Start-Service W3SVC
PS C:\Users\Administrator> .\m3_backup_and_check.ps1
=== Service status ===
W3SVC: Running
LanmanServer: Running

=== Free space on each volume ===

DriveLetter FileSystemLabel FileSystem SizeGB FreeGB
----------- --------------- ---------- ------ ------
          C                 NTFS           30  11.55
          D Data            NTFS         0.98   0.97



=== Listening TCP ports (informational) ===

LocalAddress LocalPort
------------ ---------
::                  80
::                 135
0.0.0.0            135
172.31.28.61       139
::                 445
::                3389
0.0.0.0           3389
::                5985
::               47001
::               49664
0.0.0.0          49664
::               49665
0.0.0.0          49665
::               49666
0.0.0.0          49666
::               49667
0.0.0.0          49667
::               49668
0.0.0.0          49668
::               49669
0.0.0.0          49669
::               49670
0.0.0.0          49670



=== S3 backup ===
Destination: s3://graybeal-net2220-backup-4321/course-backups/windows/2026-12-06T22-56-36-8117c85773f64208aa04d64446c5dc77/
upload: ..\..\courselab\Published\notice.txt to s3://graybeal-net2220-backup-4321/course-backups/windows/2026-12-06T22-56-36-8117c85773f64208aa04d64446c5dc77/Published/notice.txt
PASS: backup uploaded; W3SVC running; required volumes have sufficient free space
PS C:\Users\Administrator> $LASTEXITCODE
0
PS C:\Users\Administrator>
```
I've started the W3SVC again and once again our script exits with 0.

### Backup and check script code
#### m3_backup_and_check.ps1
```
# Windows Server 2022; run in an elevated PowerShell session. Set $Bucket before use.
$Bucket = 'graybeal-net2220-backup-4321'
$Source = 'C:\courselab'
$MinimumFreePercent = 10
$Failures = [System.Collections.Generic.List[string]]::new()

function Add-Failure([string]$Reason) {
    $Failures.Add($Reason)
    Write-Host "FAIL check: $Reason"
}

Write-Host '=== Service status ==='
foreach ($Name in 'W3SVC', 'LanmanServer') {
    $Service = Get-Service -Name $Name -ErrorAction SilentlyContinue
    if ($null -eq $Service) {
        Write-Host "${Name}: not installed"
        if ($Name -eq 'W3SVC') { Add-Failure 'W3SVC is not installed' }
    } else {
        Write-Host "${Name}: $($Service.Status)"
        if ($Name -eq 'W3SVC' -and $Service.Status -ne 'Running') {
            Add-Failure 'W3SVC is not running'
        }
    }
}

Write-Host "`n=== Free space on each volume ==="
try {
    $Volumes = @(Get-Volume -ErrorAction Stop | Where-Object { $_.DriveLetter -and $_.DriveType -eq 'Fixed' })
    $Volumes | Select-Object DriveLetter, FileSystemLabel, FileSystem,
        @{Name='SizeGB'; Expression={[math]::Round($_.Size / 1GB, 2)}},
        @{Name='FreeGB'; Expression={[math]::Round($_.SizeRemaining / 1GB, 2)}} |
        Format-Table -AutoSize
    if ($Volumes.Count -eq 0) { Add-Failure 'no fixed volumes found' }
    foreach ($Volume in $Volumes) {
        if ($Volume.Size -le 0) {
            Add-Failure "$($Volume.DriveLetter): has no measurable size"
        } else {
            $FreePercent = 100 * $Volume.SizeRemaining / $Volume.Size
            if ($FreePercent -lt $MinimumFreePercent) {
                Add-Failure ("{0}: has {1:N1}% free (minimum {2}%)" -f $Volume.DriveLetter, $FreePercent, $MinimumFreePercent)
            }
        }
    }
    foreach ($RequiredLetter in 'C', 'D') {
        if (-not ($Volumes | Where-Object DriveLetter -eq $RequiredLetter)) {
            Add-Failure "required volume ${RequiredLetter}: is missing"
        }
    }
} catch {
    Add-Failure "disk check failed: $($_.Exception.Message)"
}

Write-Host "`n=== Listening TCP ports (informational) ==="
try {
    Get-NetTCPConnection -State Listen -ErrorAction Stop |
        Sort-Object LocalPort, LocalAddress |
        Select-Object LocalAddress, LocalPort | Format-Table -AutoSize
} catch { Write-Host "Port report unavailable: $($_.Exception.Message)" }

Write-Host "`n=== S3 backup ==="
if ($Bucket -eq 'REPLACE_WITH_BUCKET_NAME' -or [string]::IsNullOrWhiteSpace($Bucket)) {
    Add-Failure 'S3 bucket name has not been set'
} elseif (-not (Get-Command aws -ErrorAction SilentlyContinue)) {
    Add-Failure 'AWS CLI is unavailable'
} elseif (-not (Test-Path -LiteralPath $Source -PathType Container)) {
    Add-Failure "source directory $Source is missing"
} else {
    try {
        $Files = @(Get-ChildItem -LiteralPath $Source -Recurse -File -Force -ErrorAction Stop)
        $Links = @(Get-ChildItem -LiteralPath $Source -Recurse -Force -Attributes ReparsePoint -ErrorAction Stop)
        if ($Links.Count -gt 0) { throw 'source contains a reparse point; review its target before backing up' }
        if ($Files.Count -eq 0) { throw 'source directory contains no files' }
        foreach ($File in $Files) {
            $Stream = [System.IO.File]::Open($File.FullName, 'Open', 'Read', 'ReadWrite')
            $Stream.Dispose()
        }
        $Stamp = (Get-Date).ToUniversalTime().ToString('yyyy-MM-ddTHH-mm-ss')
        $Destination = "s3://$Bucket/course-backups/windows/$Stamp-$([guid]::NewGuid().ToString('N'))/"
        Write-Host "Destination: $Destination"
        & aws s3 cp $Source $Destination --recursive --no-follow-symlinks
        if ($LASTEXITCODE -ne 0) { throw 'S3 upload failed' }
        $Listing = & aws s3 ls $Destination --recursive
        if ($LASTEXITCODE -ne 0) { throw 'could not list S3 backup for verification' }
        if (-not $Listing) { throw 'S3 backup contains no objects' }
    } catch {
        Add-Failure "backup check failed: $($_.Exception.Message)"
    }
}

if ($Failures.Count -gt 0) {
    Write-Host "FAIL: $($Failures -join '; ')"
    exit 1
}
Write-Host 'PASS: backup uploaded; W3SVC running; required volumes have sufficient free space'
exit 0
```

#### Limit of both scripts
Just because the web service may be running, doesn't mean the service/port is accessible.  We haven't checked the firewall or the security group settings, or ran an access test, locally or remotely.

# Part 11 - Write and test recovery runbook

## Linux recovery runbook

### Purpose

Restore the contents of `/srv/courselab` from a dated S3 backup into `/srv/courselab-recovery`. This procedure leaves the current course folder alone.

### Before starting
 
1. Start the AWS Learner Lab.  
2. Confirm that the Linux EC2 instance is running and connect to it with SSH.
3. Identify the bucket and available Linux backups:
  ```
  sudo aws s3 ls "s3://graybeal-net2220-backup-4321/course-backups/linux/"
  ```
4. Choose the timestamped folder you intend to restore. Record that choice before continuing.

### Restore steps

1. Set the S3 source to the **exact folder you chose**:
  ```
  BACKUP="s3://graybeal-net2220-backup-4321/course-backups/linux/[TIMESTAMPED-FOLDER]/"
  ```
2. Confirm that it contains files:
 ```
 sudo aws s3 ls "$BACKUP" --recursive
 ```
3. Stop if `/srv/courselab-recovery` already exists; inspect it before reusing that location:
  ```
  test ! -e /srv/courselab-recovery && echo "Recovery location is available"
  ```
4. Create the separate recovery directory:
  ```
  sudo mkdir /srv/courselab-recovery
  ```
5. Download the backup:
  ```
  sudo aws s3 cp "$BACKUP" /srv/courselab-recovery/ --recursive
  ```

### How to verify

1. List the restored files:
  ```
  sudo find /srv/courselab-recovery -type f
  ```
2. If the original `notice.txt` is still available, compare its hash with the restored copy:
```
  sudo sha256sum /srv/courselab/published/notice.txt /srv/courselab-recovery/published/notice.txt
```

> [!NOTE] PLEASE NOTE
>    The two hash values should match. If the original file is gone, compare the restored hash to a trusted hash recorded before the loss; without one, record that the hash comparison could not be completed.

3. Check that nginx is running and the local page responds:
```
systemctl is-active nginx
```
```
curl -f http://localhost/
```
### If it fails

Stop before copying anything over `/srv/courselab`. Record the selected S3 path, the command that failed, its error message, and the time. Contact the system owner @ 222.222.2222.

## Windows recovery runbook

### Purpose

Restore the contents of `C:\courselab` from a dated S3 backup into `C:\courselab-recovery`. This procedure leaves the current course folder alone.

### Before you start

1. Start the AWS Learner Lab.    
2. Confirm that the Windows EC2 instance is running and sign in.    
3. Open PowerShell as Administrator.    
4. Identify the bucket and available Windows backups:    
```
aws s3 ls "s3://graybeal-net2220-backup-4321/course-backups/windows/"
```
5. Choose and record the timestamped folder to restore.
### Restore steps

1. Set the S3 source to the **exact folder you chose**:
```
$Backup = 's3://[BUCKET]/course-backups/windows/[TIMESTAMPED-FOLDER]/'
```
2. Confirm that it contains files:
```
aws s3 ls $Backup --recursive
```
3. Check that the separate recovery location does not already exist:
```
Test-Path 'C:\courselab-recovery'
```
	Continue only if this returns `False`.
4. Create the recovery directory:
```
New-Item -ItemType Directory -Path 'C:\courselab-recovery'
```
5. Download the backup:
```
aws s3 cp $Backup 'C:\courselab-recovery\' --recursive
```
### How to verify

1. List the restored files:
```
Get-ChildItem 'C:\courselab-recovery' -Recurse -File
```
2. If the original `notice.txt` is still available, calculate both hashes:
```
Get-FileHash 'C:\courselab\Published\notice.txt' -Algorithm SHA256
Get-FileHash 'C:\courselab-recovery\Published\notice.txt' -Algorithm SHA256
```

> [!NOTE] PLEASE NOTE
> Compare the hash values. If the original is gone, use a trusted hash recorded before the loss; otherwise record that this comparison could not be completed.

3. Check that IIS’s web service is running:
```
 Get-Service W3SVC
```
4. Test the local web page:
```
(Invoke-WebRequest 'http://localhost' -UseBasicParsing).StatusCode
```
   A status code of `200` shows that this local request succeeded.
### If it fails

Stop before copying anything over `C:\courselab`. Record the selected S3 path, the command that failed, its error message, and the time. Contact the system owner @ 222.222.2222
# Part 12 - Add this to the Playbook



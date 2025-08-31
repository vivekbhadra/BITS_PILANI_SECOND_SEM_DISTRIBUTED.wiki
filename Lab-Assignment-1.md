# Create the AWS infrastructure  

## Key pair: AWS Console → EC2 → Key Pairs → Create (PEM).  
Created: LabAssignment1_Key_Pair  
 
## Security Group (SG): one SG for all three instances.  
Inbound  
SSH 22 from your IP.  
TCP 5001 from this security group (for SERVER1←→CLIENT, if client is an EC2 in same SG).  
TCP 5002 from this security group (for SERVER1←→SERVER2).  
If you’ll run the client from your laptop: also allow TCP 5001 from your IP.  
Outbound: allow all.  
<img width="1620" height="794" alt="image" src="https://github.com/user-attachments/assets/ed4a9a95-321d-4814-8364-08fdef7e97a3" />

## Launch 3 EC2 instances (Ubuntu 22.04, t3.micro or t2.micro is fine) in the same subnet/AZ:  
Name them: CLIENT, SERVER1, SERVER2.  
Attach the SG and your key pair.  
Note private IPs of SERVER1 and SERVER2 (you’ll use them in configs). If client is off-AWS, note SERVER1 public DNS.  

<img width="1568" height="250" alt="image" src="https://github.com/user-attachments/assets/bb2a865d-c72b-4faa-ac82-c583caab17f6" />
All the three instances have the same key and the same Security Group.  

## Connect via SSH and Install Required Tools
We'll now connect to each instance and install basic tools (e.g., netcat or Python) for server–client communication.  
```
vbhadra@vbhadra-DQ77MK:~$ chmod 400 ~/Downloads/LabAssignment1_Key_Pair.pem
vbhadra@vbhadra-DQ77MK:~$ ssh -i ~/Downloads/LabAssignment1_Key_Pair.pem ubuntu@18.130.101.24
ubuntu@ip-172-31-24-111:~$
```

## Install necessary tools on each instances
```
ubuntu@ip-172-31-24-111:~$ sudo apt update
ubuntu@ip-172-31-24-111:~$ sudo apt install netcat-openbsd -y
ubuntu@ip-172-31-24-111:~$ which nc
/usr/bin/nc
```
## Second Instance 
```
vbhadra@vbhadra-DQ77MK:~$ ssh -i ~/Downloads/LabAssignment1_Key_Pair.pem ubuntu@18.130.207.66
ubuntu@ip-172-31-24-111:~$ sudo apt update
ubuntu@ip-172-31-24-111:~$ sudo apt install netcat-openbsd -y
ubuntu@ip-172-31-24-111:~$ which nc
/usr/bin/nc
```

## Third Instance 
```
vbhadra@vbhadra-DQ77MK:~$ ssh -i ~/Downloads/LabAssignment1_Key_Pair.pem ubuntu@18.171.162.167
ubuntu@ip-172-31-24-111:~$ sudo apt update
ubuntu@ip-172-31-24-111:~$ sudo apt install netcat-openbsd -y
ubuntu@ip-172-31-24-111:~$ which nc
/usr/bin/nc
```

Notice, even though the public IPs are from different subnets, their private IPs are all in the same VPC — so they can communicate with each other using private IPs. 

## Test Netcat Communication (Basic Test)
### On Server 2
```
ubuntu@ip-172-31-26-202:~$ nc -l -p 5001
```
### On the clinet 
```
ubuntu@ip-172-31-24-111:~$ echo "hello from CLIENT to SERVER2" | nc  172.31.26.202 5001
```
### Check on Server 2
You have received the message from the Clinet as follows:
```
ubuntu@ip-172-31-26-202:~$ nc -l -p 5001
hello from CLIENT to SERVER2
```
Communication between Clinet and the Server 2 successful, hence setup is ready.  

## Roles
CLIENT — sends file request to SERVER1.  
SERVER1 — checks local file, forwards request to SERVER2, compares, and replies to CLIENT.  
SERVER2 — returns file if available.  

## Create Folder/File Structures on both the Servers
```
mkdir ~/file_storage
```

## Create a test file on both servers
#### On SERVER1
echo "This is file1 from SERVER1" > ~/file_storage/file1.txt  
#### On SERVER2
echo "This is file1 from SERVER2" > ~/file_storage/file1.txt  

## Start SERVER2 listener (port 5002)
```
nc -l -p 5002 < ~/file_storage/file1.txt
```

### Design
```
What each node does

CLIENT (client.py)
Sends GET <pathname> to SERVER1:5001 and prints/saves what it gets back.

SERVER1 (server1.py)
Listens on 5001 for client requests.
For each request:

Reads its local copy (if any) from ~/file_storage/<pathname>.

Contacts SERVER2:5002, asks for the same file.

Compares bytes.

Sends to client: one copy (if same or only one exists), two copies (if different), or an error.

SERVER2 (server2.py)
Listens on 5002, receives GET <pathname>, returns either FOUND <len>\n<bytes…> or NOTFOUND.

All messages are plain TCP with simple headers (no frameworks), so it’s easy to show/grade.
```
## Prepare folders (only on the servers)

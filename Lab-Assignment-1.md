1) Create the AWS infrastructure  

Key pair: AWS Console → EC2 → Key Pairs → Create (PEM).  
 
Security Group (SG): one SG for all three instances.  

Inbound  

SSH 22 from your IP.  

TCP 5001 from this security group (for SERVER1←→CLIENT, if client is an EC2 in same SG).  

TCP 5002 from this security group (for SERVER1←→SERVER2).  

If you’ll run the client from your laptop: also allow TCP 5001 from your IP.  

Outbound: allow all.  

Launch 3 EC2 instances (Ubuntu 22.04, t3.micro or t2.micro is fine) in the same subnet/AZ:  

Name them: CLIENT, SERVER1, SERVER2.  

Attach the SG and your key pair.  

Note private IPs of SERVER1 and SERVER2 (you’ll use them in configs). If client is off-AWS, note SERVER1 public DNS.  

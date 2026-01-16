* EC2 instances have no password and instead use SSH keys
* In the EC2 panel, select Key Pairs and create a new one
* PEM is for OpenSSH (Using the ssh command), PPK is for PuTTY (The windows application)
* Use `chmod 400 <key-name>.pem`on unix systems to secure the key, otherwise it will not work on systems other than Windows
* Security Groups are like the vSwitches and Port Groups for VMware
* They, along with key pairs, are region specific, so be careful (For this course, the North Virginia server is the one to use)
* For naming security groups, name them as such: `<name>_SG_<region>` (Example: Reece_SG_useast1)
* For SSH inbound rules, you can specify to only allow SSH from only your IP (Sucks if the IP changes or you change computers)
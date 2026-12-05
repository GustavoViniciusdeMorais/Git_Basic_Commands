# Git SSH Server
### At server
```bash
touch /home/[user]/.ssh/authorized_keys
echo "ssh-ed25519 [ssh hash here] ghost@kali.com" >> /home/[user]/.ssh/authorized_keys
service ssh restart
service ssh status
# Verify commit at server
cd home/[user]/server/crud.git && git show -q
```
### At Client
```bash
ssh-keygen -t ed25519 -C "ghost@kali.com"

eval "$(ssh-agent -s)"

ssh-add /root/.ssh/id_hack

ssh-add -l # list the loaded key by the agent

# get the public key to add in /home/[user]/.ssh/authorized_keys
cat /root/.ssh/id_hack.pub

# test ssh
ssh ghost@192.168.0.40 -p 13013

git clone ssh://gustavo@192.168.0.40:13013/home/[user]/server/crud.git
cd /crud/ && git remote -v && git show -q
```
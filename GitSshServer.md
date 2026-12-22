# Git SSH Server
- [main ssh](https://github.com/GustavoViniciusdeMorais/LinuxAdmin/blob/main/ubuntu/ssh.md)
### At server
```bash
touch /home/[user]/.ssh/authorized_keys
echo "ssh-ed25519 [ssh hash here] ghost@kali.com" >> /home/[user]/.ssh/authorized_keys
service ssh restart
service ssh status
# Verify commit at server
chown -R gustavo:gustavo home/[user]/server/crud.git
cd home/[user]/server/crud.git && git show master -q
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
cd /crud/ && git remote -v && git show master -q
```
#### Slim Debian
```bash
docker pull debian:bookworm-slim
docker run -it -d --name deb --network=host debian:bookworm-slim
docker exec -it -u 0 deb bash
```
```bash
apt update && apt install -y \
  iproute2 \
  iputils-ping \
  curl \
  wget \
  git \
  openssh-client \
  netcat-openbsd \
  net-tools \
  nmap \
  tcpdump
```
##### Client commands
```bash
nc -v 172.18.100.175 22 -w 1
```

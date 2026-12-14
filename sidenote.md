# linux虚拟机
multipass launch 24.04 --name control --cpus 2 --memory 2G --disk 10G
multipass launch 24.04 --name node1 --cpus 1 --memory 1G --disk 5G
multipass launch 24.04 --name node2 --cpus 1 --memory 1G --disk 5G

系统镜像版本：Ubuntu 24.04 LTS


Name                    State             IPv4             Image               Zone
control                 Running           192.168.252.2    Ubuntu 24.04 LTS    zone1
node1                   Running           192.168.252.3    Ubuntu 24.04 LTS    zone1
node2                   Running           192.168.252.4    Ubuntu 24.04 LTS    zone1

# ssh
multipass exec control -- ssh-keygen -t ed25519 -N "" -f /home/ubuntu/.ssh/id_ed25519
PUBKEY=$(multipass exec control -- cat /home/ubuntu/.ssh/id_ed25519.pub)
multipass exec node1 -- bash -c "echo '$PUBKEY' >> ~/.ssh/authorized_keys"
multipass exec node2 -- bash -c "echo '$PUBKEY' >> ~/.ssh/authorized_keys"

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExGKOjcI5988fC6A9+ULqG/j+wOj4PxSnW31Z2SK4mf ubuntu@control

# ansible安装在虚拟机的虚拟环境里，用venv，ubuntu不许直接往系统里装python包
每次进control虚拟机，需要激活venv
source ~/.venvs/ansible/bin/activate
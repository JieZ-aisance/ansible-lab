# linux虚拟机
multipass launch 24.04 --name control --cpus 2 --memory 2G --disk 10G
multipass launch 24.04 --name node1 --cpus 1 --memory 1G --disk 5G
multipass launch 24.04 --name node2 --cpus 1 --memory 1G --disk 5G

系统镜像版本：Ubuntu 24.04 LTS


Name                    State             IPv4             Image               Zone
control                 Running           192.168.252.2    Ubuntu 24.04 LTS    zone1
node1                   Running           192.168.252.3    Ubuntu 24.04 LTS    zone1
node2                   Running           192.168.252.4    Ubuntu 24.04 LTS    zone1
IP是创建虚拟机时自动分配的

user default: ubuntu
# ssh
multipass exec control -- ssh-keygen -t ed25519 -N "" -f /home/ubuntu/.ssh/id_ed25519
PUBKEY=$(multipass exec control -- cat /home/ubuntu/.ssh/id_ed25519.pub)
multipass exec node1 -- bash -c "echo '$PUBKEY' >> ~/.ssh/authorized_keys"
multipass exec node2 -- bash -c "echo '$PUBKEY' >> ~/.ssh/authorized_keys"

ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIExGKOjcI5988fC6A9+ULqG/j+wOj4PxSnW31Z2SK4mf ubuntu@control

# ansible安装在虚拟机的虚拟环境里，用venv，ubuntu不许直接往系统里装python包
每次进control虚拟机，需要激活venv
source ~/.venvs/ansible/bin/activate



# ansible常用命令行
程序	用途
ansible	执行一次性命令（就是上面那条）
ansible-playbook	运行 playbook，以后用得最多
ansible-inventory	查看、检查主机清单
ansible-doc	查看模块的说明文档
ansible-vault	加密密码等敏感信息
ansible-galaxy	下载和创建 roles、collections
ansible-config	查看 Ansible 的配置

# metegroup元组管理，把虚拟机分组，按照组管理
越具体越优先

# ansible-lint
用来检查代码
1，安装pip install ansible-lint 在venv环境，不在本机
2，检查 ansible-lint playbook.yaml
3，注意playbook结尾要有结尾符号，结尾符号之后不能有空格等，十分严格

# Playbook
## components
## vars
var可以写在同一个文件里，也可以创建新的yaml
自动加载，可以不在playbook里写引用，文件名必须和清单里的组名、主机名完全一致，例如
group_vars/dev.yaml	dev 组里的所有主机
## facts
facts 是 Ansible 在每台机器上自动收集到的信息：操作系统、版本、IP 地址、内存、磁盘、CPU 等等。

关于 ansible-playbook 命令的两点补充：

1. 每次都重新收集，所以信息总是最新的
2. 不需要是可以关掉 gather_facts: false 在cfg里配置

name: "{{ apache_package[ansible_facts['os_family']] }}"
ansible_facts	Ansible 内置的特殊变量，也是一个字典，里面存着 Gathering Facts 收集到的这台机器的所有信息

### jinja模版
1. {{}}占位变量符号，替换成实际的值
2. 修改变量，或者在配置文件中加入逻辑。
3. 根据条件动态地改变配置。
4. 让某个任务对多个项目进行循环

### 在playbook使用handler
目的：实现只有在受控节点上发生了改动时才执行任务。
handler会在一组任务运行完之后被调用，例如如果被指发生了变化，就重启某个服务。
1. 普通task每次都会执行
2. handler只有被notify通知，并且通知它的那个任务结果是changed时才会执行
3. 无论被通知多少次，handler都只在所有任务结束后执行一次

防止不执行的办法 force-handler
### playbook使用when

### loop
1,loop只接受列表，dict2items 的作用就是把字典转换成列表，| 是过滤器（filter）：把左边的值交给右边的函数处理，类似 Linux 命令行里的管道。server_configs | dict2items 就是"把 server_configs 转换成列表"

2， loop可以快速对比C#的foreach循环，鉴于有ai帮忙，而它的内容又很多，因此我们可以在学习完主干后，大致浏览剩余部分即可。

### Roles
1. role可以根据一套约定好的文件结构，自动加载相关的变量、文件roles/
2. 执行顺序：roles（先）→ tasks（后）→ handlers（最后）
3. 生成role空骨架的命令： 
ansible-galaxy role init roles/apache
4. 动作放在handler中的main.yaml还是task中的，取决于：这个动作是不是每次都应该确保的状态
    1）task里的描述的是期望的状态，例如：软件已经安装，文件应该是这个内容，服务在运行；
            按顺序立即执行，
            每个任务只执行一次

    2）handler里描述的是对改动的反应：只有被通知并通知他的任务是changed时候才执行
            所有task里的动作执行后统一执行，不管被通知几次，只执行一次
    
## 常用模块
文件和目录


模块	作用
⭐ file	创建/删除文件和目录，修改权限、所有者
⭐ copy	把控制节点上的文件复制到主机上，或者直接用 content 写入内容
⭐ template	和 copy 类似，但会先把文件里的 {{ 变量 }} 替换掉。生成配置文件主要靠它
lineinfile	确保文件里有（或没有）某一行，适合改配置文件里的单个设置
unarchive	解压 zip、tar.gz 等压缩包到主机上
fetch	反方向：从主机上取文件回控制节点

软件包

模块	作用
⭐ apt	Ubuntu/Debian 上安装、卸载软件
dnf	Red Hat/Rocky 系统上的对应模块
package	通用写法，自动选择 apt 或 dnf
pip	安装 Python 包
get_url	从网上下载文件，比如下载安装脚本

服务

模块	作用
⭐ systemd_service	启动、停止、重启服务，设置开机自启。Blazor 应用就是注册成 systemd 服务来运行
service	通用写法，不限于 systemd

用户和权限

模块	作用
user	创建、删除用户
group	创建、删除用户组

执行命令（尽量少用，前面说过它们每次都报 changed）

模块	作用
command	执行一条命令
shell	和 command 类似，但支持管道 |、重定向 > 等 shell 语法

调试和检查

模块	作用
⭐ debug	打印信息或变量的值，排查问题时最常用
ping	测试连接
assert	检查某个条件是否成立，不成立就让任务失败
wait_for	等待某个端口打开，比如等应用启动完成后再进行下一步
uri	发送 HTTP 请求，可以用来检查网站能不能访问


有🌟的是部署blazor常用的

# 补充
1. shell 
你在终端里输入的每一行命令，并不是直接交给操作系统执行的，而是先交给一个叫 shell 的程序解读。常见的 shell 有 bash、sh，你 Mac 上用的是 zsh。
2. command 是windows上的一种shell，和zsh是一种


# Reference
1， https://docs.ansible.com/projects/ansible/latest/getting_started/index.html
三个虚拟机部署，虚拟机清单，元组metagroup管理虚拟机

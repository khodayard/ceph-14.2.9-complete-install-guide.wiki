* Install a minimal centos 7:

    * one hdd for os and 4 other hdds for each node: all vmdk from standard RAID5 10K datastore on vmfs
    * assign two network card, ens192 for public and ens224 for private
    * take public network from IaaS provider and assign their DNS and gateway as default gw.
    * partitioning on the first hdd for os and standard.
    * disable kdump

* Login and config the template:
```bash
yum install telnet open-vm-tools wget curl bash-completion* chrony.x86_64 python-setuptools.noarch yum-plugin-priorities tcpdump.x86_64 bind-utils.x86_64 net-tools.x86_64
vi /etc/chrony.conf # set IaaS provider NTP server or leave it as default if you don't have access to a local one.
vi /etc/selinux/config # disable SELinux

systemctl restart chronyd.service 
systemctl enable chronyd.service 
chronyc sources # you should see a * at the beginning of the line.


nmcli connection modify ens224 ipv6.method ignore ipv4.method manual ipv6.method ignore connection.autoconnect yes ipv4.never-default yes ipv4.addresses 10.20.30.1/2



sudo yum install -y https://dl.fedoraproject.org/pub/epel/epel-release-latest-7.noarch.rpm



useradd -d /home/cphus -m cphus
passwd cphus


echo "cphus ALL = (root) NOPASSWD:ALL" | sudo tee /etc/sudoers.d/cphus
chmod 0440 /etc/sudoers.d/cphus

[root@node1 ~]# cat /etc/hosts
127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
33.33.33.34  node1 node1.ceph.cls
33.33.33.35  node2 node2.ceph.cls
33.33.33.36  node3 node3.ceph.cls
[root@node1 ~]#

[root@node1 ~]# cat /home/cphus/.ssh/config 
Host node1
   Hostname node1
   User cphus
Host node2
   Hostname node2
   User cphus
Host node3
   Hostname node3
   User cphus
[root@node1 ~]# 

sudo su - cphus
ssh-keygen
chmod 700 .ssh/
chmod 644 .ssh/config 
ssh-copy-id node1
```

Poweroff this machine and convert it to template in vCenter.
Populate 3 VMs from this machine and:
```bash
hostnamectl set-hostname node#.ceph.cls
```
And of course change ip address of ens192 and ens224 accordingly.

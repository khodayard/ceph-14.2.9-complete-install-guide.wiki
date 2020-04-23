Just ssh to node1 (or your ceph-admin node) with cphus user.

Make sure you can ssh to all nodes without a password (node# and node#.ceph.cls), you may use `ssh-keygen` and `ssh-copy-id`.

Then you may start:

```bash

sudo yum -y install epel-release centos-release-ceph-nautilus centos-release-openstack-stein
sudo yum -y install ceph-ansible
cd /usr/share/ceph-ansible/
cp -a site.yml.sample site.yml
cd group_vars/
cp -a mgrs.yml.sample mgrs.yml
cp -a mons.yml.sample mons.yml
cp -a osds.yml.sample osds.yml
cp -a rgws.yml.sample rgws.yml
cp -a all.yml.sample all.yml


[root@node1 group_vars]# cat all.yml | grep -v ^# | grep -v ^$
---
dummy:
ceph_origin: repository
ceph_repository: community
ceph_repository_type: cdn
ceph_stable_release: nautilus
fetch_directory: ~/ceph-ansible-keys
monitor_interface: ens192
public_network: 172.20.151.241/29
cluster_network: 10.20.30.0/24
mon_group_name: mons
osd_group_name: osds
rgw_group_name: rgws
mgr_group_name: mgrs
grafana_server_group_name: grafana-server
radosgw_civetweb_port: 80
radosgw_frontend_port: "{{ radosgw_civetweb_port if radosgw_frontend_type == 'civetweb' else '80' }}"
radosgw_interface: ens192
dashboard_admin_password: PASSWORD
grafana_admin_password: PASSWORD
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# cat mons.yml | grep -v ^# | grep -v ^$
---
dummy:
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# cat mgrs.yml | grep -v ^# | grep -v ^$
---
dummy:
ceph_mgr_packages:
  - ceph-mgr
  - ceph-mgr-dashboard
  - ceph-mgr-diskprediction-local
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# cat rgws.yml | grep -v ^# | grep -v ^$
---
dummy:
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# cat osds.yml | grep -v ^# | grep -v ^$
---
dummy:
devices:
  - /dev/sdb
  - /dev/sdc
  - /dev/sdd
  - /dev/sde
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# 
[root@node1 group_vars]# cat /etc/ansible/hosts | grep -v ^# | grep -v ^$
[all:vars]
ansible_ssh_user=cphus
ansible_become=true
ansible_become_method=sudo
ansible_become_user=root
[mons]
node1.ceph.cls
[mgrs]
node1.ceph.cls
[rgws]
node1.ceph.cls
[grafana-server]
node1.ceph.cls
[osds]
node1.ceph.cls
node2.ceph.cls
node3.ceph.cls
[root@node1 group_vars]# 
[root@node1 group_vars]# 


cd ..
ansible-playbook site.yml
```

grafana will be downloaded from docker.io and in Iran you will need VPN for it, so you will have to temporarily ssh from another host to 10.20.30.1 and run vpn and change nameservers to 8.8.8.8.

Remember to change nameserver back when you're done with the installation.

Every ansible run will need this VPN settings or grafana-server will fail on node1, but it worths it!

You can find some screenshots [here](https://www.linkedin.com/posts/khodayar_ansible-ceph-howto-activity-6658667172354637824-Yq2L/)
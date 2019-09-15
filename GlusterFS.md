#### Install GlusterFS (Ansible task)
```
- name: Install dependencies for GlusterFS
  apt:
    name: software-properties-common
    update_cache: yes
    state: present

- name: Add an Apt signing key for GlusterFS
  apt_key:
    url: https://download.gluster.org/pub/gluster/glusterfs/3.12/rsa.pub
    state: present

- name: Add GlusterFS repo
  apt_repository:
    repo: ppa:gluster/glusterfs-3.12
    state: present

- name: Install GlusterFS package
  apt:
    name: glusterfs-server
    update_cache: yes
    state: present
```

#### Create distrubuted volume vol01
```
sudo gluster volume create vol01 replica 2 transport tcp \
storage01:/gluster/vol01 storage02:/gluster/vol01 force
```

#### Common commands
```
gluster volume info vol01
gluster volume start vol01
```
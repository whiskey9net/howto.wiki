#### Common examples
```
- name: Ensure /etc/hosts are set
  lineinfile:
    path: /etc/hosts
    line: "{{ item.line }}"
  with_items:
    - { line: '10.100.0.85      storage01' }
    - { line: '10.100.0.86      storage02' }
```
```
- name: Enable apache2 service
  systemd:
    name: apache2
    state: started
    enabled: yes
```
```
- name: Create a directory if it does not exist
  file:
    path: /etc/some_directory
    state: directory
    mode: '0755'
    owner: admin1
    group: admin1
```
```
- name: Copy file with owner and permissions
  copy:
    src: /srv/myfiles/foo.conf
    dest: /etc/foo.conf
    owner: foo
    group: foo
    mode: '0644'
```
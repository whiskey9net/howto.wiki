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
# ansible-aos-stdlib

Ansible galaxy modules for Alcatel-Lucent Enterprise OmniSwitch devices:

* ale_aos_ping: try to connect to device via ssh
* ale_aos_command: send command to device and can search for a string in the command's output
* ale_aos_config: send configurations to device using commands list or text file with one command per line

Usage:

~~~~
---
- name: This is a test for ale_aos_ping module
  hosts: ale
  connection: local
  roles:
    - gmoisio.ale_aos
  vars:
    ansible_python_interpreter: "python"
  tasks:
    - name: Test ale_aos_ping Python module
      ale_aos_ping: 
        host: "{{ inventory_hostname }}"
        username: admin
        password: switch
~~~~

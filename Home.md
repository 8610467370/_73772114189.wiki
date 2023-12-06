sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible



---
- name: Setup Registration Files and Install Tree
  hosts: localhost
  become: true

  tasks:
    - name: Create Registration_Number.txt
      file:
        path: /path/to/Registration_Number.txt
        state: touch

    - name: Create Registration_Number
      file:
        path: /path/to/Registration_Number
        state: touch

    - name: Install tree package
      apt:
        name: tree
        state: present



git add ansible_playbook.yml
git commit -m "Add Ansible playbook for file creation and package installation"
git push origin main


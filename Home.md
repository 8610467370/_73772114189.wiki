sudo apt update
sudo apt install software-properties-common
sudo apt-add-repository --yes --update ppa:ansible/ansible
sudo apt install ansible



---
- name: Setup Registration Directory and File
  hosts: localhost
  tasks:
    - name: Create directory
      file:
        path: "/path/to/_73772114189"
        state: directory

    - name: Create 73772114189.txt
      file:
        path: "/path/to/_73772114189/73772114189.txt"
        state: touch

    - name: Install tree package
      apt:
        name: tree
        state: present




git add ansible_playbook.yml
git commit -m "Add Ansible playbook for file creation and package installation"
git push origin main


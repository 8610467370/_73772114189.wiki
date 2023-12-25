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
        path: "/path/to/Registration_Number"
        state: directory

    - name: Create Registration_Number.txt
      file:
        path: "/path/to/Registration_Number/Registration_Number.txt"
        state: touch

    - name: Install tree package
      apt:
        name: tree
        state: present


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


1.	Download and install Docker in the Ubuntu VM 1M
2.	Create an account in DockerHub with the personal email ID 1M
3.	Do the following things in the Docker: 4M
a.	Pull the image called alpine
b.	Tag the alpine image with your register_number
c.	Push the new image to the dockerhub
4.	Document all the steps with screenshots in GitHub Wiki 1M



1.	Download and install Prometheus in the Ubuntu VM 1M
2.	Configure Prometheus to scrape basic metrics from the machine itself. 1M
3.	Confirm that Prometheus is up and running by accessing its web interface 1M
4.	Check the "Targets" page to ensure that Prometheus is successfully scraping metrics. 1M
5.	Document all the steps in GitHub Wiki 


1.	Download and install Grafana in the Ubuntu VM 1M
2.	Configure Prometheus as a data source in Grafana. 1M
3.	Create a simple Grafana dashboard that visualizes metrics collected by Prometheus 2M
4.	Document all the steps in GitHub Wiki 1M


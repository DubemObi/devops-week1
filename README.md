# DevOps Week 1

This repository contains the tasks and practical activities I completed during Week 1 of my DevOps internship training.

## Activities Completed

### Linux Fundamentals

During this section, I practiced basic Linux terminal navigation and file management commands including:

* `pwd`
* `ls`
* `cd`
* `mkdir`
* `cat`
* `sudo`

I navigated directories, created folders, viewed files, and explored system log directories such as `/var/log`.

## Networking Basics

I practiced basic networking and troubleshooting commands including:

* `nslookup`
* `ping`
* `curl`
* `ss -tulnp`
* `ip addr show`

I used these commands to:

* Check domain IP addresses
* Test server connectivity
* Send HTTP requests
* View listening ports and services
* View local IP address information

I also learned how ports, DNS, IP addresses, and AWS Security Groups are used in networking and cloud environments.

## Git and GitHub

I created and managed a local Git repository and practiced:

* Initializing a repository
* Staging files
* Creating commits
* Viewing commit history
* Pushing code to GitHub

Commands used:

```bash
git init
git add .
git commit -m "message"
git log --oneline
git push
```

## AWS Foundations

### EC2 Setup

I launched my first EC2 instance using Amazon Linux and connected to it using SSH.

### Steps Completed

* Created an AWS account
* Configured an IAM user
* Launched an EC2 instance
* Created and downloaded a key pair
* Configured Security Group rules for SSH and HTTP
* Connected to the server through SSH
* Installed and started Nginx
* Accessed the server through the browser using the public IP

### Commands Used

```bash
chmod 400 my-key.pem
ssh -i my-key.pem ec2-user@YOUR_PUBLIC_IP
```

### Nginx Installation

```bash
sudo yum install -y nginx
sudo systemctl start nginx
sudo systemctl status nginx
```

### Public IP Address
http://16.171.31.175/

##

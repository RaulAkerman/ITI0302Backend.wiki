Steps to get your CI/CD running:
  
-  Make a gitlab-runner on the server

-  Make a  .gitlab-ci.yml fail in your repository where you store instructions/commands for you runner (example: https://gitlab.com/gitlab-org/gitlab/-/blob/master/lib/gitlab/ci/templates/Docker.gitlab-ci.yml).

# Example (our use case)  
stages:  
  - build  
  - deploy  
  
build webproject:  
  stage: build  
  only:  
    refs:  
      - main  
  tags:  
    - main  
  script:  
    - echo "working"  
    - ./mvnw package  
    - docker build -t webproject .  
  
  
deploy webproject:  
  stage: deploy  
  only:  
    refs:  
      - main  
  tags:  
    - main  
  script:  
    - cd /home/ubuntu/webproject  
    - docker-compose down  
    - docker-compose up -d  
  
# Next

Gitlab repository -> settings -> CI/CD -> runners. This is where you will find the neccessary tokens and urls to set up your gitlab runner.

Server (add sudo to the start of the commands where needed (linux systems)):
-  apt-get install gitlab-runner  ---> install gitlab runner
-  gitlab-runner register         ---> start registration proccess (should give all instructions in the terminal):

gitlab-ci coordinator URL <you get this from your gitlab repo>  
gitlab-ci token <you get this from your gitlab repo>  
description <your desired description>  
tags <add tags you would like the runner to have>  
executor <your required executor>  





*For more info/troubleshooting follow this link: https://www.fosstechnix.com/how-to-install-gitlab-runner-on-ubuntu/

OR (the same thing as specified on the website):
 
# **Step 1**: Install GitLab Runner on Ubuntu
Run below command to install latest GitLab Runner on Ubuntu 20.04 LTS

**sudo apt-get install gitlab-runner**

use below commands to install specific version of GitLab Runner on Ubuntu.

**apt-cache madison gitlab-runner
sudo apt-get install gitlab-runner=10.0.0**
Command to check GitLab Runner version

**sudo gitlab-runner -version**
**Output:**

Version:      13.4.1
Git revision: e95f89a0
Git branch:   13-4-stable
GO version:   go1.13.8
Built:        2020-09-25T20:03:43+0000
OS/Arch:      linux/amd64
To check status if GitLab Runner service is running or not

**sudo gitlab-runner status
Output:**

Runtime platform                                    arch=amd64 os=linux pid=29368 revision=e95f89a0 version=13.4.1
gitlab-runner: Service is running!
Commands to Start, Stop and Restart GitLab Runner

sudo gitlab-runner start
sudo gitlab-runner stop
sudo gitlab-runner restart

# **Step 2: Grant sudo Permission to GitLab Runner User (was not needed for our case)**

After install GitLab Runner you will see gitlab-runner user in /home directory

cd /home
ls
Output:

gitlab-runner ubuntu
To grant sudo permission to gitlab-runner user, ope the visudo file

sudo visudo
Add the gitlab-runner user in sudoers group and set NOPASSWD as shown below

gitlab-runner ALL=(ALL:ALL) ALL
 gitlab-runner ALL=(ALL) NOPASSWD: ALL 
Output:

Host alias specification

User alias specification

Cmnd alias specification

User privilege specification
root    ALL=(ALL:ALL) ALL
gitlab-runner ALL=(ALL:ALL) ALL

Members of the admin group may gain root privileges
%admin ALL=(ALL) ALL

Allow members of group sudo to execute any command
%sudo   ALL=(ALL:ALL) ALL

See sudoers(5) for more information on "#include" directives:

includedir /etc/sudoers.d
gitlab-runner ALL=(ALL) NOPASSWD: ALL  

# Step 3: Register GitLab Runner to GitLab on Ubuntu
1. First login to GitLab Server with Username and Password.

login to gitlab server with username and password
2. Click on your project and select Settings

goto gitlab project settings
3. Navigate to Settings and click on CI/CD inside this click on Expand of Runners section

goto gitlab CICD and expand
4. Copy GitLab server URL and Registration Token as shown below.

copy the gitlab server url and token
5. Paste GitLab Server URL and Token in registration command as below

$ gitlab-runner register --name project-name-runner --url https://gitlab.fosstechnix.com --registration-token  Uc7yzxTMzsXhXJx3zgM
OR

sudo gitlab-runner register
OR

if you want to register gitlab-runner with docker executor then use below command

sudo gitlab-runner register \
  --non-interactive \
  --url "GITLAB_SERVER_URL" \
  --registration-token "REGISTRATION_TOKEN" \
  --description "docker-runner" \
  --executor "docker" \
  --docker-image ubuntu:latest
6. Copy above command. Login to GitLab runner server through SSH and paste & run copied command on command line.

Follow the default options until which agent you need to register and then select agent as shown below

register gitlab runner using ssh
7. Once you registered Runner for project then you will get runner as below,

gitlab runner activated
Successfully, We have performed GitLab Runner Registration.

Error: This job is stuck because the project doesn’t have any runners online assigned to it. Go to Runners page.

Solution:

You have added tags while registering GitLab Runner however you have not added tags for your Job.

Follow below steps to add tags.

1. Navigate to Settings and click on CI/CD inside this click on Expand of Runners section

2. Go to Runners and check on Indicates whether this runner can pick jobs without tags Box



# Course materials:
Gitlab -> Settings -> Runner  
Specific runners (install gitlab runner)  
If asked choose shell runner  
We are using production server as our CI Runner (usualy not a good idea)  
Install Java 17: apt install openjdk-17-jdk openjdk-17-jre  
Add docker run rights to gitlab-runner  
sudo usermod -aG docker gitlab-runner  
sudo service docker restart   
Create a .gitlab-ci.yml file  

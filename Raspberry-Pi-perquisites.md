How to set up Docker on your raspberry pi. Make sure you have the [latest](https://www.raspberrypi.com/software/) image of Raspbian OS installed on your pi. 

# Docker Install
**1. Update and Upgrade**

Start by updating and upgrading the system. This ensures you install the latest version of the software.
Open a terminal window and run the command:

`sudo apt-get update && sudo apt-get upgrade`

**2. Download and run docker install script**

`curl -fsSL https://get.docker.com -o get-docker.sh`

Execute the script using the command:

`sudo sh get-docker.sh`

**3. install Docker Compose**

`sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)"  -o /usr/local/bin/docker-compose`

`sudo mv /usr/local/bin/docker-compose /usr/bin/docker-compose`

`sudo chmod +x /usr/bin/docker-compose`

**3. Check Docker Version and Info**

Check the version of Docker on your Raspberry Pi by running

`docker version`

If a docker version is listed you successfully installed docker on your PI

# Sqlite3 install

**1. Install sqlite**

All you need to do to install SQLite is to run the following command.

`sudo apt install sqlite3`


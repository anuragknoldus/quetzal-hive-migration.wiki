For installing HIVE via Docker you need to install Docker first. You can find Docker official documentation [here](https://docs.docker.com/engine/installation/linux/docker-ce/ubuntu/#set-up-the-repository).
### Steps to Install Docker
* First, add the GPG key for the official Docker repository to the system:
> $ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
* Add the Docker repository to APT sources:
> $ sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
* Next, update the package database with the Docker packages from the newly added repo:
> $ sudo apt-get update
* Make sure you are about to install from the Docker repo instead of the default Ubuntu 16.04 repo:
> $ apt-cache policy docker-ce

Notice that docker-ce is not installed, but the candidate for installation is from the Docker repository for Ubuntu 16.04. The docker-ce version number might be different.
* Finally, install Docker:
> $ sudo apt-get install -y docker-ce

The output should be similar to the following, showing that the service is active and running:

**Output**

***
> ● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2016-05-01 06:53:52 CDT; 1 weeks 3 days ago
   Docs: https://docs.docker.com
   Main PID: 749 (docker
***

### Steps to Install HIVE via Docker
* You need a Dockerfile to install Hive via Docker. You can get the Dockerfile in the [project](https://github.com/anuragknoldus/quetzal-hive-migration/tree/develop/docker).
* Keep Dockerfile in a folder and open terminal in that folder.
* To create a container run the following command:- 
> $ sudo docker build -t hive-docker .
* Let's run a container using the latest image of Ubuntu.
> $ sudo docker run -it hive-docker

Your command prompt should change to reflect the fact that you're now working inside the container and should take this form:-

**Output**

***
>`root@d9b100f2f636:/#`

***




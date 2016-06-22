### Rebuild client installation
----

Rebuild client requires [docker](https://www.docker.com) engine 1.9.1 or newer and bash.

#### Installing docker

---

 Docker engine installation for various operating systems and distributions is described at [[https://docs.docker.com/engine/installation/]].

##### Docker installation fine tuning

For the best experience following docker engine tuning is recommended

###### Configure docker CLI for non-privileged access
  * create group `docker`
  * add your user into this group
  * restart docker service

###### Example
    groupadd docker
    gpasswd -a ${USER} docker
    service docker restart

###### Disable docker warning regarding loop devices
  * Add `DOCKER_STORAGE_OPTIONS=--storage-opt dm.no_warn_on_loop_devices=true` directive into `docker-storage` configuration file (`/etc/sysconfig/docker-storage` on most systems)

#### Installing rebuild

---

Rebuild is installed from source tree. Get the required version from rebuild repository or released source tarballs, cd into `cli` subfolder of the source tree and run `make install` as super user.

    git clone https://github.com/daynix/rebuild.git
    cd rebuild/cli
    sudo make install

##### Testing installation

    rbld help

Having rebuild client installed see [[Client configuration]] chapter for further instructions.
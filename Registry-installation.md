### Rebuild environments registry installation
----

Rebuild can store published environments in either private [docker registry](https://docs.docker.com/registry/), [Docker Hub](https://hub.docker.com) or native Rebuild registry that may be deployed on any file system directory or mount point.

#### Installing private docker registry

---

 See [[https://docs.docker.com/engine/installation/]] for detailed description of docker registry server installation process.

See also [[https://docs.docker.com/registry/insecure/]] for simplified case of insecure registry installation which is great for evaluation and home use purposes.

Having docker registry installed see [[Client configuration]] chapter for further instructions.

#### Installing native Rebuild registry

---

Native Rebuild registry does not require installation. Just create a directory or mount a remote storage and put its path to Rebuild configuration file. Rebuild will recognize and populate it automatically on the first use.

Consult [[Client configuration]] chapter for information regarding Rebuild configuration file.

#### Using the Docker Hub

---

In the case of the Docker Hub no local installation is needed. Just put your docker hub's account URL into the rebuild configuration file as described at [[Client configuration]] chapter.
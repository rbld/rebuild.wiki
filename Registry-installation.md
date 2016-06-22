### Rebuild environments registry installation
----

Rebuild requires docker registry to store published environments. One may use a private [docker registry](https://docs.docker.com/registry/) or the [Docker Hub](https://hub.docker.com) for this purpose.

#### Installing private docker registry

---

 See [[https://docs.docker.com/engine/installation/]] for detailed description of docker registry server installation process.

See also [[https://docs.docker.com/registry/insecure/]] for simplified case of insecure registry installation which is great for evaluation and home use purposes.

Having docker registry installed see [[Client configuration]] chapter for further instructions.

#### Using the Docker Hub

---

In the case of the Docker Hub no local installation is needed. Just put your docker hub's account URL into the rebuild configuration file as described at [[Client configuration]] chapter.
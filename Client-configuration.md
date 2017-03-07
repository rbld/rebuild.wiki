### Rebuild client configuration
----

Rebuild client configuration is stored in `rebuild.conf` (located in `$HOME/.rbld/rebuild.conf` after installation).

#### Configuring remote

---

In order to use rebuild `search`, `deploy` and `publish` features, environment registry type and location need to be set in the rebuild configuration file `rebuild.conf`.

For Docker registries, `rebuild.conf` should look like:

    REMOTE_NAME=origin
    REMOTE_TYPE_origin="docker"
    REMOTE_origin="<REGISTRY IP>:<REGISTRY PORT>"

For native Rebuild registry:

    REMOTE_NAME=origin
    REMOTE_TYPE_origin="rebuild"
    REMOTE_origin="<ABSOLUTE PATH TO REGISTRY ROOT DIRECTORY>"

For Docker Hub registry:

    REMOTE_NAME=origin
    REMOTE_TYPE_origin="dockerhub"
    REMOTE_origin="<NAMESPACE>/<REPOSITORY>"

#### Examples

---

Docker:

    user@localhost:~$ cat $HOME/.rbld/rebuild.conf
    REMOTE_NAME=origin
    REMOTE_TYPE_origin="docker"
    REMOTE_origin="10.0.110.110:5000"

Native Rebuild registry:

    user@localhost:~$ cat $HOME/.rbld/rebuild.conf
    REMOTE_NAME=origin
    REMOTE_TYPE_origin="rebuild"
    REMOTE_origin="/mnt/rebuild-registry"

Docker Hub:

    user@localhost:~$ cat $HOME/.rbld/rebuild.conf
    REMOTE_NAME=origin
    REMOTE_TYPE_origin="dockerhub"
    REMOTE_origin="rbld/environments"